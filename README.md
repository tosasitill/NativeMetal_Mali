# NativeMetal V2（Mali）

Apple Metal 直达 MediaTek MT6993 上的 ARM Mali v14 GPU（Valhall 架构，gpu_id `0xe8800010`，Panfrost arch 14）的用户态实现。本仓库的主体是 NativeV2 线（`NativeV2/`）；同目录下的 `General/` 是并存的默认线源码，供对照（见末尾）。

- 来源：`ios_plj110` 仓库 `x9/metal/`，快照提交 `ad5fb970`（`main`）。
- `feat/native-metal-v2` 上的 nmv2 修复已全部合入，`main` 包含其全部提交并在其后继续推进。

## 状态

| 项 | 状态 |
|---|---|
| 代码 | 已合入 `feat/native-metal-v2` 并推进到 `main` |
| 主机侧测试（Rust、ABI、编译器、内核 v2 宿主夹具） | 通过（见下方"主机检查"） |
| iOS 设备 | 已上机迭代；黑屏、tiler 分箱等排查记录在上游 `NOTES.md`（533–535 串口日志、r2046/r2047 诊断候选） |

> 设备侧的最新结论以上游 `NOTES.md` 为准。本 README 不记录未经核实的设备结果。

## 目录

- `NativeV2/objc/`：ObjC++ 前端。`X9NativeMetalV2.mm` 是入口，动态 `_MTLDevice` 子类 `X9NMV2MetalDevice`；`X9NMV2Present.mm` 是呈现路径；`X9NMV2Compiler.mm` 调用编译器。
- `NativeV2/rust/`：
  - `x9nm-schema`：协议结构体的 Rust 绑定。
  - `x9nm-plan`：CommandPlan arena、fence/event 表、VA 分配器、资源池，以及 CSF 编码（与内核 `x9_render_cs.inc` 逐位比对）。`mali_v14.rs` 由 `tools/gen_mali_desc.py` 从 Mesa v14.xml 生成。
  - `x9nm-ffi`：C ABI（`x9nm_*` 导出）。
- `NativeV2/cpp/`：AIR → NIR → Valhall 编译器（依赖 Mesa）。`tools/build-ios.sh` 为 iOS 交叉编译脚本。
- `NativeV2/schema/`：四份协议合同，是唯一来源。`tools/gen_schema.py` 生成 C 头与 Rust 绑定，`--verify` 做三方 offsetof 比对。
- `NativeV2/plugin/`：插件侧文件。
- `NativeV2/tools/`：生成器、对账（`reconcile.py`）、FFI 头校验（`check_ffi_header.py`）、宿主检查脚本（`run_host_checks.sh`）。
- `NativeV2/docs/`：设计文档。
  - [`emitter.md`](NativeV2/docs/emitter.md)：CSF 发射器
  - [`binding-model.md`](NativeV2/docs/binding-model.md)：着色器绑定约定
  - [`p4-p6-contract.md`](NativeV2/docs/p4-p6-contract.md)：Phase 4–6 合同（frontend ⇄ planner ⇄ compiler ⇄ kernel）
  - [`present.md`](NativeV2/docs/present.md)：呈现路径（零拷贝 / RESOLVE 拷贝到 scan-out / CPU 拷贝回退）
  - `reconciliation/`：Metal API 对账表（28 张 TSV + SUMMARY.md）

## 主机检查

```sh
sh NativeV2/tools/run_host_checks.sh
```

脚本依次执行：schema 与 FFI 头校验、`reconcile.py --check`、Rust 测试（`RUSTFLAGS="-D warnings" cargo test`）、内核 v2 宿主夹具、以及编译器的单元/缓存/C API 测试（需要 Mesa 构建）。

**注意**：该脚本假设完整的 `ios_plj110` 目录布局。它引用 `x9/kernel/src/iokit/...` 和 `x9/tools/tests/x9_render_v2_host.cpp`，这两处不在本仓库中，因此在本仓库单独运行会失败。

环境变量：
- `MESA_SRC`：Mesa 源码目录（默认 `/root/ref/mesa`）。
- `MESA_BUILD`：Mesa 构建目录（默认 `$MESA_SRC/build-x9`，需要 `src/compiler/nir/libnir.a`）。

## 构建（iOS）

- 需要 Mac 上的 Xcode 与 iOS SDK。
- 编译器：在 Mac 上用 `NativeV2/cpp/tools/build-ios.sh` 交叉编译 `NativeV2/cpp`（输出目录 `NativeV2/cpp/build-ios`）。
- NativeV2 bundle 由完整仓库中的 `x9/build/scripts/build-native-metal.py` 构建。

## 运行时开关（boot token）

- `x9_metal_native=1`：启用 NativeV2。同时默认开启 group lease（`x9_group_lease`，置 0 回到 held 模型）和全局 tiler heap 上限（`x9_tiler_heap_mb`，默认 256 MiB）。
- `x9_present_cpu_copy`：与 `x9_metal_native` 一起决定 scan-out 路径（`X9 SCANOUT` 日志会打印两者取值）。
- 环境变量 `NATIVE_METAL_FENCE_WAIT_TIMEOUT_MS`：fence 等待超时，默认 30 s，范围 1–120 s。

上机日志关键词：
- `X9 NMV2: device class built`
- `X9 NMV2: device published gpu_id=… kernel_abi=…`
- `X9 NMV2: selftest PASS`
- `X9 RENDER LEASE: group lease ON`
- `X9 RENDER TILER: global tiler heap limit 256 MiB`

## 依赖

- Mesa（PanVK / v14 genxml / NIR）：编译器与描述符生成依赖它。
- 内核 `SweetX9Render` v2 ABI（在完整仓库 `x9/kernel` 中，不在本仓库）。

## General 线（同目录，对照用）

`General/` 是默认线（`x9_metal_render=1`，经 metal2vulkan 与 PanVK 到内核 CSF 引擎）。它与 NativeV2 共享 `bridge/` 发现入口；`X9GeneralMetalFactory.mm` 读取 `x9_metal_native` 决定分流。

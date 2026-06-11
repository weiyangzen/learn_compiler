# Research: sources/bpf-next/include/linux/firmware/xlnx-zynqmp.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/xlnx-zynqmp.h`
- Purpose: comprehensive firmware ABI header for Xilinx/AMD ZynqMP/Versal PM, reset, clock, notifier, pinctrl, secure register, loader, and shutdown services.
- Important symbols/config:
  - Version constants for PM/TZ and SiP service.
  - PM/TF-A command IDs, payload sizing constants, feature/family masks.
  - Major enums: `pm_module_id`, `pm_api_cb_id`, `pm_api_id`, `pm_ret_status`, `pm_ioctl_id`, `pm_query_id`, reset enums, shutdown/request enums, config enums.
  - Core structs: `struct zynqmp_pm_query_data`, `struct fpga-related family/feature IDs` via included headers.
  - Two varargs entry points: `zynqmp_pm_invoke_fn()` and `zynqmp_pm_invoke_fw_fn()`.
  - Massive `CONFIG_ZYNQMP_FIRMWARE`-gated API with inline `-ENODEV` fallbacks.
- Dependencies: includes `linux/err.h`, integer types, and subordinate crypto/UFS headers.
- Integration role: base contract for many platform drivers; higher-level helpers like the event manager build on these API IDs and notifier semantics.
- Risks: very wide API surface with many integer-coded enums; easy to mix node IDs, IOCTL IDs, and API IDs. Stubbed fallbacks preserve compileability but shift errors to runtime.
- Study notes: best read as protocol taxonomy. The header also shows platform scope creep: PM, secure services, FPGA loading, pinctrl, SD/GEM config all share one firmware channel.

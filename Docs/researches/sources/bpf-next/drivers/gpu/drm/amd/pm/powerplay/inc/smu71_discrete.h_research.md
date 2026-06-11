# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu71_discrete.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu71_discrete.h`
Purpose: packed ABI header for SMU7.1 discrete-GPU power-management tables, scoreboards, fuse data, fan policy, MC timing/register tables, and CAC/logging payloads. It extends `smu71.h` and is explicitly dual-used by host code and non-`SMC_MICROCODE` firmware-facing layouts.

Important symbols/configuration: `VDDC_ON_SVI2`/`VDDCI_ON_SVI2`/`MVDD_ON_SVI2`; the core `SMU71_Discrete_DpmTable`; per-domain level structs (`GraphicsLevel`, `MemoryLevel`, `LinkLevel`, `UvdLevel`, `ExtClkLevel`); `SMU71_Discrete_MCRegisters`; `SMU71_Discrete_FanTable`; runtime scoreboards such as `SMU71_MclkDpmScoreboard`, `SMU71_UlvScoreboard`, `SMU71_VddGfxScoreboard`, `SMU71_AcpiScoreboard`; packed fuse/log/CAC structs. Conditional `SMU__DYNAMIC_MCARB_SETTINGS` and `SMU__DGPU_ONLY` change available types and array sizes.

Dependencies/integration role: depends on `smu71.h` for shared constants like level counts, PID controller type, and DTE dimensions. This file is the concrete discrete board contract: driver-populated tables, firmware-read offsets, and telemetry/log buffers must all agree byte-for-byte.

Risks: layout fragility from `#pragma pack`; many fields are raw register images or small enums without type safety; function-pointer fields inside scoreboards are ABI-sensitive; conditional compilation can silently alter structure presence; naming is inconsistent across generations (`padding`, `padding1`, etc.), making diff-based maintenance error-prone.

Study notes: treat `SMU71_Discrete_DpmTable` as the anchor, then map referenced sub-structs. The scoreboards reveal runtime controller state, while `PmFuses`, CAC, and log structs show calibration and telemetry channels that later generations retain with incremental evolution.

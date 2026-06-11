# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/ppsmc.h

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/ppsmc.h`
- Purpose: shared firmware-interface header defining PPSMC message IDs, flags, enums, and wire-width typedefs for legacy power-management SMU communication.
- Important symbols/configuration: `PPSMC_Msg`/`PPSMC_Result` types; message constants used throughout KV code such as `PPSMC_MSG_DPM_Enable`, `PPSMC_MSG_SCLKDPM_SetEnabledMask`, `PPSMC_MSG_UVDPowerON/OFF`, `PPSMC_MSG_EnableBAPM`, and KV/CI-specific extended IDs in the `0x12d+` range.
- Dependencies: none beyond integer typedefs already present in the kernel environment.
- Integration role: the numeric ABI between host driver code and SMU firmware. `kv_smc.c` and `kv_dpm.c` depend on these IDs being exact.
- Risks: duplicated macro definition for `PPSMC_MSG_PCIeDPM_Disable`; any mismatch with firmware message numbering breaks power management silently or catastrophically. `#pragma pack(push, 1)` suggests adjacent firmware-facing structures elsewhere depend on packed layout discipline.
- Study notes: treat this as ABI, not ordinary constants. When tracing behavior, map each backend action to its corresponding `PPSMC_MSG_*` value here.

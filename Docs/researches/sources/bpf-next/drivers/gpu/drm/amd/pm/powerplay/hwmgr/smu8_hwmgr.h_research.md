# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.h

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.h`
- Purpose: internal data model for the SMU8 backend.
- Important symbols/config: defines hardware limits (`SMU8_NUM_NBPSTATES`, `SMU8_MAX_HARDWARE_POWERLEVELS`), DPM state/action enums, `smu8_sys_info`, `smu8_power_level`, `smu8_power_state`, `cc6_settings`, and the large `smu8_hwmgr` backend state block.
- Dependencies/integration: layout is consumed directly by `smu8_hwmgr.c`; the `magic` field in `smu8_power_state` is part of its runtime type-checking convention.
- Risks/study notes: this header is effectively the private ABI for SMU8 power management; many mutable fields are shared across routines, so understanding lifecycle and ownership is essential before changing policy logic.

# Research: sources/bpf-next/drivers/gpu/drm/radeon/kv_dpm.h

Source group: `group-001779-ef5886337198`
Grouped report: `Docs/researches/groups/group-001779-ef5886337198_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/kv_dpm.h`
- Purpose: private interface for KV DPM. It defines the per-power-state/per-device data structures, feature flags, SMU table caches, and prototypes shared by `kv_dpm.c` and `kv_smc.c`.
- Important symbols/configuration: SMU table sizing constants like `SMU__NUM_SCLK_DPM_STATE`; register-script types in `enum kv_pt_config_reg_type`; power level/state structs `kv_pl` and `kv_ps`; BIOS-derived system description `kv_sys_info`; central runtime state `kv_power_info`, which caches caps, boot/current/requested states, SMU offsets, uploaded table entries, and per-block power-gate/DPM state.
- Dependencies/integration: includes `smu7_fusion.h` for firmware table layouts, `trinity_dpm.h` for legacy SUMO/TRINITY types and constants, and `ppsmc.h` for SMU message enums. Function prototypes expose the low-level SMU helpers consumed by the DPM logic.
- Risks: `kv_power_info` is large and mixes immutable BIOS data, current policy, SMU SRAM offsets, cached table payloads, and runtime flags, so partial initialization mistakes can be hard to spot. The interface assumes callers understand which fields are host-endian versus big-endian firmware payload fields.
- Study notes: this header is the map for `kv_dpm.c`. Start with `kv_power_info`, then cross-reference each field to where it is filled, uploaded, or read back.

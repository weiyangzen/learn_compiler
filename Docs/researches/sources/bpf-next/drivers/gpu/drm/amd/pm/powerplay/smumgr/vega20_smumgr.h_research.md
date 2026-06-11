# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.h

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.h`
- Purpose: declares Vega20 SMU11 backend state plus exported helpers for features, activity-monitor coefficients, PPT address setup, and SMC-running detection.
- Important symbols/config: `struct smu_table_entry`, `entry[TABLE_COUNT]`, `SMU_FEATURES_{LOW,HIGH}_{MASK,SHIFT}`, and API declarations such as `vega20_set_activity_monitor_coeff()`.
- Dependencies/integration: couples `hwmgr.h` with `smu11_driver_if.h`; this header is the shared contract for the Vega20 SMU table manager.
- Risks/study notes: table indexing must stay consistent with `TABLE_COUNT` enums; the header reveals the Vega20 backend keeps no extra policy state beyond allocated SMU tables.

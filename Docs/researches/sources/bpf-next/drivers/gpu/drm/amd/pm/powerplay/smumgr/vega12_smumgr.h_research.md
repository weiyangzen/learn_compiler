# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.h

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.h`
- Purpose: declares Vega12 SMU table storage and 64-bit feature-mask helpers.
- Important symbols/config: `struct smu_table_entry`, `struct smu_table_array entry[TABLE_COUNT]`, `SMU_FEATURES_{LOW,HIGH}_{MASK,SHIFT}`, and exported `vega12_*smc_features` APIs.
- Dependencies/integration: includes `hwmgr.h`, `vega12/smu9_driver_if.h`, and `vega12_hwmgr.h`; unlike Vega10, the per-entry struct omits `table_id`, so callers pass enum values directly.
- Risks/study notes: low/high mask macros are part of the ABI contract for message splitting; header structure strongly suggests Vega12 table ids are identical to entry indices.

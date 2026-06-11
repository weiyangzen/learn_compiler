# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.c

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.c`
- Purpose: Vega12 SMU9 manager following the same buffer-transfer model, extended for split 64-bit SMU feature masks and more table types.
- Important symbols/config: `vega12_copy_table_{from,to}_smc`, `vega12_enable_smc_features`, `vega12_get_enabled_smc_features`, `vega12_smu_init/fini/start_smu`, and `vega12_smu_funcs`; allocates PPT, watermarks, PM status log, AVFS fuse override, OverDrive, and metrics tables.
- Dependencies/integration: depends on `TABLE_COUNT`/table enums from `vega12/smu9_driver_if.h`, `smu9_smumgr` message helpers, `amdgpu_bo_*`, and HDP cache management.
- Risks/study notes: every transfer assumes the target table slot was initialized with nonzero `version`/`size`; error returns are normalized to `-EINVAL`; `tools_size` remains hardcoded. The visible evolution from Vega10 is mostly in feature-mask handling and supported table inventory.

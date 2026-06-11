# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.c

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.c`
- Purpose: SMU9/Vega10 manager built around SMU table transfers via VRAM buffers rather than direct SRAM table assembly.
- Important symbols/config: `vega10_copy_table_{from,to}_smc`, `vega10_enable_smc_features`, `vega10_verify_smc_interface`, `vega10_smu_init/fini/start_smu`, and `vega10_smu_funcs`; allocates tables for PPT, watermarks, AVFS, tools log, and AVFS fuse override.
- Dependencies/integration: uses `amdgpu_bo_create_kernel/free`, HDP flush/invalidate, `cgs_get_firmware_info`, SMU message helpers from `smu9_smumgr`, and SMU9 driver-interface types like `PPTable_t` and `Watermarks_t`.
- Risks/study notes: VF mode skips feature toggles and table uploads for security; `tools_size` is hardcoded to `0x19000`; many failures collapse to `-EINVAL`, hiding the original error. This file is useful as the first “table DMA to SMU” generation to compare against Vega12/Vega20.

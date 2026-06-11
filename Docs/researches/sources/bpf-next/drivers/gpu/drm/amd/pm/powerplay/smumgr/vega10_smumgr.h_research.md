# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.h

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.h`
- Purpose: defines the minimal Vega10 SMU backend container and exported feature helpers.
- Important symbols/config: `MAX_SMU_TABLE`, `struct smu_table_entry` with explicit `table_id`, `struct smu_table_array`, and `struct vega10_smumgr`.
- Dependencies/integration: consumed by `vega10_smumgr.c`; `smu_table_entry` combines host-side BO handle, CPU pointer, GPU address, size, version, and SMU table selector.
- Risks/study notes: table-count and `table_id` mapping must stay aligned with firmware enums defined elsewhere; unlike later headers, this one bakes the SMU table id into each entry.

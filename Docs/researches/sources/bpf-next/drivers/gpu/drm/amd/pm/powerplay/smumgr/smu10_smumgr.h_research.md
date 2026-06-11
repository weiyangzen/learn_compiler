# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.h

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.h`
Purpose: private SMU10 backend state and shared table metadata.

Important symbols/configuration: `struct smu_table_entry` records version, byte size, firmware table ID, GPU address, CPU pointer, and BO handle. `struct smu_table_array` is a fixed `MAX_SMU_TABLE` array. `struct smu10_smumgr` currently only wraps that array.

Dependencies: depends on `rv_ppsmc.h` and `smu10_driver_if.h` for table IDs and layout expectations, plus amdgpu BO types.

Integration role: `hwmgr->smu_backend` storage for SMU10. Table copy helpers index into this structure by table ID.

Risks: the implementation assumes table IDs map cleanly onto fixed array indexes; expanding firmware tables without increasing `MAX_SMU_TABLE` or auditing all call sites will break transfers.

Study notes: small header because most protocol specifics live in firmware interface headers, not here.

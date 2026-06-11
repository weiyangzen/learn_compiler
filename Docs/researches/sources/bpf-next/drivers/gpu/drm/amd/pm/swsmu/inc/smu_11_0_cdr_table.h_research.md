# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_11_0_cdr_table.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_11_0_cdr_table.h`
Purpose: embeds static PRBS data tables used for CDR/DQ toggle patterns. The only exported content is two large `static unsigned int` arrays, `NoDbiPrbs7[]` and `DbiPrbs7[]`, wrapped in `#pragma pack(push, 1)` though no structs are present. Integration role is firmware/training data source; risks are object-size bloat from header-defined non-`const` statics in every includer, and silent corruption if the required byte/alignment properties change.

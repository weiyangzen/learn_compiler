# Research: sources/bpf-next/include/linux/pti.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pti.h`
Purpose: generic wrapper for page-table-isolation init/finalize hooks. If `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION` is enabled it includes `<asm/pti.h>`, otherwise `pti_init()` and `pti_finalize()` are empty inlines. Integration is arch mitigation bootstrap glue; study note is that the real semantics are arch-owned.

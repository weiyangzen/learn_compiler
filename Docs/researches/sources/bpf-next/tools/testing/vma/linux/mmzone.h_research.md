# Research: sources/bpf-next/tools/testing/vma/linux/mmzone.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/linux/mmzone.h`
Purpose: minimal zone/mmzone header for the VMA userspace build. Important symbols/config: `struct zone`, `pg_data_t`, `for_each_online_pgdat`, `MAX_PAGE_ORDER`, `pageblock_*` helpers. Dependencies/integration: provides just enough memory-zone definitions for imported MM code. Risks/study notes: iteration helpers depend on externally provided `first_online_pgdat/next_online_pgdat`; semantics are skeletal.

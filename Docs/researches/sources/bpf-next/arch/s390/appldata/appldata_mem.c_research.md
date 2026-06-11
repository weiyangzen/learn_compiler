# Research: sources/bpf-next/arch/s390/appldata/appldata_mem.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/appldata/appldata_mem.c`
- Purpose: appldata producer for memory-management statistics.
- Important symbols: packed `struct appldata_mem_data` defines the binary record format; `appldata_get_mem_data()` fills page I/O, swap, allocation/fault, RAM, cache, and swap totals; `ops` registers record ID `APPLDATA_RECORD_MEM_ID`.
- Dependencies: VM event counters, `si_meminfo()`, `si_swapinfo()`, node page state helpers, and appldata base registration.
- Integration/risk/study notes: the packed record is externally consumed and version-sensitive; comments explicitly warn that format changes require product/version coordination.

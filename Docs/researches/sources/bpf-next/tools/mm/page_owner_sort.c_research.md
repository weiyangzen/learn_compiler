# Research: sources/bpf-next/tools/mm/page_owner_sort.c

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/page_owner_sort.c`
Post-processor for `/sys/kernel/debug/page_owner` dumps that can filter, cull duplicates, and sort by several criteria. Core pieces: `block_list` aggregation records, regex-based field extractors (`order`, `pid`, `tgid`, `comm`, `ts_nsec`), filter state `fc`, sort state `sc`, `compare_cull_condition()`, `compare_sort_condition()`, and merge-after-sort deduplication. Integration role: offline analysis tool that converts verbose page_owner traces into grouped reports. Risks: many integer comparators return simple subtraction (overflow-prone), `max_size = st.st_size / 100` is a heuristic capacity guess, memory ownership is only partially cleaned up, and correctness depends on page_owner text format stability.

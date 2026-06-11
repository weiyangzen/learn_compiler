# Research: sources/bpf-next/drivers/md/dm-vdo/priority-table.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/priority-table.c`
- Purpose: fixed-range O(1) priority queue using one FIFO bucket per priority plus a 64-bit non-empty bitset.
- Important symbols/config:
  - Hard limit: `MAX_PRIORITY`=63 because search vector is a single `u64`.
  - Internal structs: `bucket`, `priority_table`.
  - APIs: `vdo_make_priority_table`, `vdo_free_priority_table`, `vdo_reset_priority_table`, `vdo_priority_table_enqueue`, `vdo_priority_table_dequeue`, `vdo_priority_table_remove`, `vdo_is_priority_table_empty`.
  - Search optimization: `ilog2(table->search_vector)` finds highest non-empty priority.
- Dependencies/integration:
  - Uses list heads embedded in caller-owned entries; no wrapper allocation.
- Risks:
  - `vdo_reset_priority_table()` unlinks bucket heads from contained entries without walking entries; callers must tolerate entries still linked among themselves but detached from table semantics.
  - Entry removal assumes the entry belongs to this table or at least some compatible bucket/list.
- Study notes:
  - Within a priority, dequeue order is FIFO because enqueue appends to tail and dequeue removes head.

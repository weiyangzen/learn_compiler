# Research: sources/bpf-next/drivers/md/dm-vdo/priority-table.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/priority-table.h`
- Purpose: public API for the bounded-priority queue.
- Important symbols/config:
  - Declares create/free/reset/enqueue/dequeue/remove/empty-check.
  - Header comments explicitly describe O(1) behavior and embedded-list ownership model.
- Dependencies/integration:
  - Only depends on kernel `list_head`.
- Risks:
  - Max priority bound is enforced at creation/use, but the header leaves the concrete limit to implementation.
- Study notes:
  - Designed for “small non-negative integer priorities”; changing an entry’s priority requires remove + re-enqueue.

# Research: sources/bpf-next/lib/parman.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/parman.c`
Purpose: manager for a linear array partitioned into contiguous priority chunks, where inter-priority order matters but intra-priority order does not.
Important symbols: `struct parman` holds callback ops, selected algorithm, counts, and ordered `prio_list`; only the “lsort” algorithm is present via `parman_lsort_item_add/remove`; helpers shift items up/down between indices using caller-supplied `ops->move`, and resize capacity with `ops->resize`.
Dependencies: `linux/parman.h`, linked lists, external callbacks `resize` and `move`.
Integration role: generic scheduler/allocator helper for hardware tables or arrays that must stay grouped by priority while minimizing reshuffles.
Risks: all concurrency is external; `parman_prio_init()` must be called before using a priority bucket; shrinking occurs opportunistically when spare capacity reaches `resize_step`; item indices are mutable and maintained by the library.
Study notes: addition finds the insertion boundary by scanning existing priorities, then shifts later priority heads down one slot; removal does the reverse by filling holes with the chunk’s last item.

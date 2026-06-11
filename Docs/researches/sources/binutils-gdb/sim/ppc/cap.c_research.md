# Research: sources/binutils-gdb/sim/ppc/cap.c

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/cap.c`
Implements a simple capability database mapping monotonically assigned external integer handles to internal pointers. `cap_create`, `cap_init`, `cap_internal`, `cap_external`, `cap_add`, and `cap_remove` operate on a linked list of `cap_mapping` nodes, with basic consistency checks during `cap_init`. It depends on allocator/debug helpers like `ZALLOC`, `ASSERT`, `error`, and the typedefs from `cap.h`/`basics.h`. Risks are linear-time lookup/removal, no reuse or compaction of handle numbers after removal, and strict corruption assumptions in `cap_init` that can abort if persisted lists are not in descending contiguous order.

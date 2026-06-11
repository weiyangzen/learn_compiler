# Research: sources/binutils-gdb/sim/common/hw-alloc.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-alloc.c`
- Purpose: implements per-device heap tracking so allocations tied to a `struct hw` can be reclaimed automatically at device deletion.
- Important symbols: `struct hw_alloc_data` is a linked list of allocations; `hw_zalloc`, `hw_malloc`, `hw_free`, `create_hw_alloc_data`, and `delete_hw_alloc_data` are the public lifecycle hooks.
- Dependencies/integration: hangs off `me->alloc_of_hw` in `struct hw`; used by nearly every hardware subsystem through `HW_ZALLOC`/`HW_MALLOC`.
- Risks/study notes: `hw_malloc` also uses `zalloc`, so its name suggests non-zeroed allocation but behavior is zero-initialized; `delete_hw_alloc_data` repeatedly calls `hw_free`, so list integrity is critical.

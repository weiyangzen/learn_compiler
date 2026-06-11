# Research: sources/binutils-gdb/sim/common/hw-alloc.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-alloc.h`
- Purpose: public interface for the per-device allocator.
- Important symbols: convenience macros `HW_ZALLOC`, `HW_MALLOC`, `HW_NALLOC`, `HW_NZALLOC`; function declarations for `hw_zalloc`, `hw_malloc`, `hw_free`, and `hw_strdup`.
- Dependencies/integration: included by `hw-main.h`, so device code gets allocator helpers automatically.
- Risks/study notes: the API contract implies ownership is bound to a `struct hw`; mixing plain `malloc`/`free` with this allocator defeats automatic cleanup.

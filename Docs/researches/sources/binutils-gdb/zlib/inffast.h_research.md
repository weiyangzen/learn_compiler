# Research: sources/binutils-gdb/zlib/inffast.h

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/inffast.h`
- Purpose: private declaration header for `inflate_fast()`, with an explicit warning that applications must not use it. It exposes one internal symbol: `void ZLIB_INTERNAL inflate_fast(z_streamp strm, unsigned start);`
- Dependencies/integration: used by internal inflate implementations only and depends on types from `zlib.h` transitively. Risks/study notes: this is pure internal ABI glue; its simplicity hides the strong preconditions enforced by callers.

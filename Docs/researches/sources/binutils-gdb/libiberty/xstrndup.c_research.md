# Research: sources/binutils-gdb/libiberty/xstrndup.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/xstrndup.c`
- Purpose: fail-fast bounded string duplication using `strnlen` and `XNEWVEC`.
- Important symbols/config: computes bounded length, allocates `len + 1`, writes final NUL, copies `len` bytes.
- Dependencies/integration/risks/study notes: same role as `strndup`, but aligned with libiberty’s fail-fast allocator model.

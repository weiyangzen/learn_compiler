# Research: sources/binutils-gdb/libiberty/stpcpy.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/stpcpy.c`
- Purpose: fallback `stpcpy` implementation returning `dst + strlen(src)` after copying the terminating NUL.
- Important symbols/config: computes `len = strlen(src)` and uses `memcpy(dst, src, len + 1) + len`.
- Dependencies/integration/risks/study notes: depends on `strlen` and `memcpy`; used where system `stpcpy` is missing. Like the standard function, it assumes non-overlapping buffers.

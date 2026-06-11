# Research: sources/binutils-gdb/libiberty/xstrdup.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/xstrdup.c`
- Purpose: fail-fast `strdup` using `XNEWVEC`.
- Important symbols/config: allocates `strlen(s) + 1` and copies the bytes with `memcpy`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h` allocation macros and string headers. This is the ownership-safe counterpart to plain `strdup`.

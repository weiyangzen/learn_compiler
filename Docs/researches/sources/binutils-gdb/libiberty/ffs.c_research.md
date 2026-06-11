# Research: sources/binutils-gdb/libiberty/ffs.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/ffs.c`
- Purpose: fallback implementation of `ffs`, returning the 1-based position of the least-significant set bit.
- Important symbols/configuration: single loop shifting right until bit 0 is set.
- Dependencies/integration: no headers or libiberty dependencies; pure compatibility shim.
- Risks/study notes: only operates on `int`, so semantics match old libc expectations rather than wider types.

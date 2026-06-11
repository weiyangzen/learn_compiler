# Research: sources/binutils-gdb/gnulib/import/ffs.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/ffs.c`
Purpose: portable `ffs(int)` implementation. It prefers compiler intrinsics, then MSVC `_BitScanForward`, then a de Bruijn lookup, then a naive loop.

Important symbols: `ffs`, `__builtin_ffs`, `_BitScanForward`. The de Bruijn table is hard-coded for 32-bit `int`.

Dependencies: `<strings.h>`, `<limits.h>`, optional `<intrin.h>`. Integration role is straightforward libc compatibility for consumers expecting `ffs`.

Risks/study notes: behavior depends on compile-time compiler detection and `CHAR_BIT * sizeof(int)`. The fallback path is correct but slower on unusual integer widths.

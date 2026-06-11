# Research: sources/binutils-gdb/libiberty/rindex.c

Source group: `group-000525-f0e5b7cb4630`
Grouped report: `Docs/researches/groups/group-000525-f0e5b7cb4630_research.md`

## `sources/binutils-gdb/libiberty/rindex.c`
Purpose: compatibility stub for obsolete BSD `rindex()` by delegating to standard `strrchr()`.

Important symbols/configuration: exports `char *rindex(const char *s, int c)` and declares `extern char *strrchr(const char *, int);` directly instead of including `<string.h>`.

Dependencies: only `strrchr` from the C library.

Integration role: source-compatibility helper for older code that still references `rindex`, allowing libiberty consumers to build without changing those call sites.

Risks: very small surface, but the hand-written external prototype bypasses normal header inclusion and assumes the platform `strrchr` signature matches exactly.

Study notes: purely a shim; no extra behavior beyond standard `strrchr`.

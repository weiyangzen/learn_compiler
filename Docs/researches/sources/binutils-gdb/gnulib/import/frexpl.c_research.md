# Research: sources/binutils-gdb/gnulib/import/frexpl.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/frexpl.c`
Purpose: `long double` wrapper around `frexp` logic. It either aliases to `frexp` when `long double == double`, or includes `frexp.c` in `USE_LONG_DOUBLE` mode.

Important symbols/configuration: `HAVE_SAME_LONG_DOUBLE_AS_DOUBLE`, `frexpl`, `USE_LONG_DOUBLE`. This is compile-time sharing rather than runtime branching.

Dependencies: `<math.h>` in alias mode, otherwise `frexp.c`. Integration role is the public `frexpl` entrypoint for gnulib numerics.

Risks/study notes: inclusion-based reuse means the semantics are entirely controlled by macros; auditing `frexpl` requires reading `frexp.c` too. ABI assumptions hinge on the configure probe for “same long double as double”.

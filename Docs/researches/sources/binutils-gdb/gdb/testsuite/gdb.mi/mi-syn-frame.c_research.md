# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-syn-frame.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-syn-frame.c`
Synthetic-frame test mixing explicit breakpoints (`foo`), a deliberate crash path in `bar`, a signal handler `handler`, and `have_a_very_merry_interrupt()` that delivers `SIGALRM` while sleeping. It depends on signals and platform-specific illegal-instruction fallbacks, and its role is to let MI observe dummy/signal frames; timing and signal delivery are the main fragility points.

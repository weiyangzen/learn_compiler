# Research: sources/binutils-gdb/gnulib/import/m4/fcntl.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/fcntl.m4`
Purpose: checks whether system `fcntl` is usable for `F_DUPFD`, `F_DUPFD_CLOEXEC`, `F_GETFD`, and gnulib fd-hook semantics. Important macros are `gl_FUNC_FCNTL` and `gl_REPLACE_FCNTL`; outputs include `HAVE_FCNTL`, `REPLACE_FCNTL`, and `FCNTL_DUPFD_BUGGY`, with dependencies on `gl_USE_SYSTEM_EXTENSIONS`, `gl_FCNTL_H_DEFAULTS`, `AC_CANONICAL_HOST`, and optionally `gl_TEST_FCHDIR`. Integration role: central switch that decides whether `lib/fcntl.c` participates in the portability layer. Risks/study notes: runtime tests cover errno correctness and CLOEXEC inheritance; Linux intentionally prefers replacement for old-kernel semantics, and cross-compile guesses are host-specific.

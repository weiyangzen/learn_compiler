# Research: sources/binutils-gdb/gnulib/import/m4/frexp.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/frexp.m4`
Purpose: checks for `frexp` in libc or libm and verifies correctness on denormals, infinities, and negative zero. Important macros are `gl_FUNC_FREXP`, `gl_FUNC_FREXP_NO_LIBM`, `gl_CHECK_FREXP_NO_LIBM`, `gl_FUNC_FREXP_WORKS`; outputs include `HAVE_FREXP`, `HAVE_FREXP_IN_LIBC`, `REPLACE_FREXP`, and `FREXP_LIBM`. Integration role: decides whether `lib/frexp.c` is needed and whether `-lm` must be linked. Risks/study notes: runtime validation is significant; cross guesses special-case NetBSD, IRIX, and MinGW/MSVC split behavior.

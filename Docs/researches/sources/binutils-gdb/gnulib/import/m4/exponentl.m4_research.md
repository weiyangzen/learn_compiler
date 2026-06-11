# Research: sources/binutils-gdb/gnulib/import/m4/exponentl.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/exponentl.m4`
Long-double analogue of `exponentd.m4`, probing the word/bit location of the exponent and defining `LDBL_EXPBIT0_WORD` and `LDBL_EXPBIT0_BIT`. The main macro is `gl_LONG_DOUBLE_EXPONENT_LOCATION`, with limited cross-build knowledge for native Windows toolchains and otherwise many “unknown” outcomes. It integrates with `isnan.c`’s long-double path. Risk is even higher than for `double`, since long-double representations vary widely across ABIs and compilers.

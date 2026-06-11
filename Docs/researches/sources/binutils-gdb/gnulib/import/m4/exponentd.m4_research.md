# Research: sources/binutils-gdb/gnulib/import/m4/exponentd.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/exponentd.m4`
Runtime probe that discovers where the exponent bits live inside a `double`, emitting `DBL_EXPBIT0_WORD` and `DBL_EXPBIT0_BIT`. The macro `gl_DOUBLE_EXPONENT_LOCATION` writes results through a generated program and has cross-build fallbacks based on endianness and ARM mixed-endian caveats. It integrates directly with `isnan.c` and similar bit-level floating-point code. Risk is high because floating-point layout probing is architecture- and ABI-sensitive.

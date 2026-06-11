# Research: sources/binutils-gdb/gnulib/import/isnan.c

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/isnan.c`
Implements NaN detection without depending on libm, parameterized at compile time for `float`, `double`, or `long double`. Important symbols are the `USE_LONG_DOUBLE`/`USE_FLOAT` selection macros, `FUNC`, `DOUBLE`, exponent-bit location macros (`DBL_EXPBIT0_*`, `LDBL_EXPBIT0_*`, etc.), `memory_double`, and the IEEE/CPU-specific branches for x87-style extended precision. It depends on `config.h`, `float+.h`, `float.h`, `string.h`, and configure-generated bit-layout macros; this is core floating-point portability glue. Risks are high subtlety around signaling NaNs, non-IEEE formats, compiler constant-folding quirks, and architecture-specific long-double encodings.

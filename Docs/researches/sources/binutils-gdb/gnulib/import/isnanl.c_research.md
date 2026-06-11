# Research: sources/binutils-gdb/gnulib/import/isnanl.c

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/isnanl.c`
Builds the long-double implementation by defining `USE_LONG_DOUBLE` and including the generic `isnan.c`. It exists to instantiate the shared NaN-detection algorithm for `long double` without duplicating logic. Study note: behavior inherits all architecture-specific risks from `isnan.c`, especially extended-precision layouts.

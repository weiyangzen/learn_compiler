# Research: sources/binutils-gdb/gnulib/import/isnand.c

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/isnand.c`
Builds the double-specific implementation by including the generic `isnan.c` without defining a precision selector macro. Integration is purely compile-time code reuse, with `rpl_isnand` selected by the included file’s defaults. Risk/study note: this file is thin, but understanding it requires reading `isnan.c`’s macro parameterization.

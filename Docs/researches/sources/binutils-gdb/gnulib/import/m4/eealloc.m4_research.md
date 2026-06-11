# Research: sources/binutils-gdb/gnulib/import/m4/eealloc.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/eealloc.m4`
Configures whether `malloc(0)` and `realloc(NULL,0)` return non-NULL, defining `MALLOC_0_IS_NONNULL` and `REALLOC_0_IS_NONNULL`. Important macros are `gl_EEALLOC`, `gl_EEMALLOC`, and `gl_EEREALLOC`, based on Autoconf internals `_AC_FUNC_MALLOC_IF` and `_AC_FUNC_REALLOC_IF`. It integrates into allocation wrappers that care about exact zero-size behavior. Risk is low; this is a straightforward behavior probe.

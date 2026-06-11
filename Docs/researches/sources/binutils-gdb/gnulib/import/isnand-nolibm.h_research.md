# Research: sources/binutils-gdb/gnulib/import/isnand-nolibm.h

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/isnand-nolibm.h`
Header wrapper for double-precision NaN tests that prefers libc/builtin `isnan` when available and otherwise redirects `isnand` to `rpl_isnand`. Important configuration is `HAVE_ISNAND_IN_LIBC` plus compiler checks for builtins. It integrates as the public double-specific entry point used by callers that want a libm-free API. Risk is low; the main detail is macro replacement versus external function declaration.

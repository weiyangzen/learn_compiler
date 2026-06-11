# Research: sources/binutils-gdb/gnulib/import/isnanl-nolibm.h

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/isnanl-nolibm.h`
Long-double counterpart to `isnand-nolibm.h`, exposing `isnanl` via builtin/libc when possible or `rpl_isnanl` otherwise. Important configuration is `HAVE_ISNANL_IN_LIBC` plus compiler-specific fallback logic, especially that clang lacks `__builtin_isnanl` so the generic builtin is used. It integrates as the public long-double NaN interface. Risk is again low but precision-specific behavior depends on compiler frontend support.

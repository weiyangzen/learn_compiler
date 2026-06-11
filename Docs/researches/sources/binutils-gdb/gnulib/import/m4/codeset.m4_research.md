# Research: sources/binutils-gdb/gnulib/import/m4/codeset.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/codeset.m4`
Simple gettext-origin macro that checks for `<langinfo.h>` and `nl_langinfo(CODESET)` support, defining `HAVE_LANGINFO_CODESET` when available. The macro is `AM_LANGINFO_CODESET`. It feeds source such as `localcharset.c`, which has major alternative paths depending on this result. Risk is minimal.

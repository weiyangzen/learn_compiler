# Research: sources/binutils-gdb/gnulib/import/hard-locale.h

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/hard-locale.h`
Declares the `hard_locale(int category)` helper and documents that callers must pass an `LC_*` category other than `LC_ALL`. Its only direct dependency is `<stdbool.h>`, and it is the public interface paired with `hard-locale.c`. Risk is minimal; the main usage constraint is the category contract.

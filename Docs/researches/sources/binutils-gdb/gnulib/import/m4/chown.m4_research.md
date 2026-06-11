# Research: sources/binutils-gdb/gnulib/import/m4/chown.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/chown.m4`
Comprehensively tests `chown` semantics: existence, symlink dereference behavior, `-1` uid/gid handling, trailing-slash correctness, and ctime updates. Important macros are `AC_FUNC_CHOWN`, `gl_FUNC_CHOWN`, and `gl_FUNC_CHOWN_FOLLOWS_SYMLINK`, which set `HAVE_CHOWN`, `REPLACE_CHOWN`, and bug defines like `CHOWN_TRAILING_SLASH_BUG`. It integrates into gnulib’s file-metadata portability layer. Risk is high in the sense that this file encodes multiple nonportable filesystem semantics and depends on runtime probes or host guesses.

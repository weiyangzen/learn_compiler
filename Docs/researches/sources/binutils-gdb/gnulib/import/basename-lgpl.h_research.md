# Research: sources/binutils-gdb/gnulib/import/basename-lgpl.h

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/basename-lgpl.h`
Purpose: declares `last_component` and `base_len`, documenting gnulib’s basename semantics in detail. Important configuration is `DOUBLE_SLASH_IS_DISTINCT_ROOT`, plus `_GL_ATTRIBUTE_PURE` on both functions. Integration role is to provide a stable path-splitting API whose behavior differs deliberately from libc `basename` and the shell `basename` utility. Study note: the comments are the real contract, especially for trailing slashes and root cases.

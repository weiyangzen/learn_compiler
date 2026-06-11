# Research: sources/binutils-gdb/libiberty/ldirname.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/ldirname.c`
- Purpose: malloc-returning dirname counterpart to `lbasename`.
- Important symbols/configuration: macro-generated `dos_ldirname` and `unix_ldirname`; `ldirname` dispatches on filesystem type. It copies the prefix before the basename and trims one trailing separator.
- Dependencies/integration: depends on `lbasename` behavior, `filenames.h`, separator macros, and libc `malloc`/`memcpy`.
- Risks/study notes: unlike POSIX `dirname`, paths without separators return an empty string, not `"."`. Memory ownership is always with the caller.

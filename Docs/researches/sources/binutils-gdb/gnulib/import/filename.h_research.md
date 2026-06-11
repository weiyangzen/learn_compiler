# Research: sources/binutils-gdb/gnulib/import/filename.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/filename.h`
Purpose: cross-platform filename/path macros. It abstracts slash handling, drive prefixes, and absolute-vs-relative path tests.

Important symbols: `ISSLASH`, `HAS_DEVICE`, `FILE_SYSTEM_PREFIX_LEN`, `IS_ABSOLUTE_FILE_NAME`, `IS_RELATIVE_FILE_NAME`, `IS_FILE_NAME_WITH_DIR`. Windows-family logic distinguishes drive-prefixed paths and the “drive-relative” `c:` case.

Dependencies: only `<string.h>`. Integration role is as a shared low-level path policy header used by filename concatenation and likely many higher-level file utilities.

Risks/study notes: these are macro APIs, so inputs can be evaluated multiple times. Semantics intentionally differ across Unix vs Windows/Cygwin/OS2/DOS, especially for drive-relative forms.

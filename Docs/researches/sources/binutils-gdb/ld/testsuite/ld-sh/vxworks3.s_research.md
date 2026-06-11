# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks3.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks3.s`
Companion file for the 511-function library, emitting 511 `.long foo\@` references via the same macro serial mechanism. Purpose is mass relocation/reference generation against the library’s symbols. Integration is stress-testing relocation resolution at scale. Study note: data-only consumers like this are good at exposing symbol-index overflow or table layout bugs.

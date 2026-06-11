# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-amd64-entry-value.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-amd64-entry-value.c`
Small optimized C testcase for AMD64 entry-value handling in MI. Important symbols are `different`, `validity`, and `invalid`, plus the `asm("breakhere_*:")` labels that create stable break locations after argument transformations and calls to `e`; `noinline,noclone` preserves call boundaries. Dependencies are plain C plus compiler support for GNU attributes and inline asm labels. Study focus is how parameter values survive optimization, when entry values are valid/invalid, and how call-site metadata should map back to user-visible arguments.

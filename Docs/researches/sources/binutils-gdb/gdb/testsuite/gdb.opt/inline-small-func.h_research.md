# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-small-func.h

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-small-func.h`
Header-only inline callee with global definition `int counter = 42` and always-inline `callee()` setting it to zero. Depends on GNU inline attributes. Risk/study: defining a non-`static` global in a header is normally dangerous, but here it is likely included in exactly one TU.

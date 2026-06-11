# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/sections-1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/sections-1.s`
Catalog of Mach-O section-switch directives and section spellings that GCC was emitting for Darwin, spanning text/data/coalesced sections, Objective-C sections, and DWARF debug sections. It depends on many Mach-O-specific pseudo-ops like `.objc_class`, `.mod_init_func`, `.cstring`, and explicit `__SEGMENT,__section,attributes` tuples. Study note: this is a coverage manifest more than a behavior test, and is valuable as a visible map of accepted Darwin section syntax.

# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-bkw5.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bkw5.s`
Purpose: macro-generated scale test for thousands of `.word` case entries, optional `extra`, and forced secondary jump-table creation after `.fill 32768`. Macros `case`, `case_label`, and `padder` build the table and labels deterministically. Risk/study: this is a stress harness for table size, macro expansion, and broken-word fixups.

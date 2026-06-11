# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-cet-ibt-inval.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-cet-ibt-inval.s`
Purpose: negative CET test for indirect-branch-tracking toggles. Important configuration is `.arch .ibt` followed by `.arch .noibt`, with `endbr32` and `endbr64` emitted under both. Integration role is checking that feature disablement is enforced by GAS diagnostics; risk/study note: the file is intentionally invalid in part, so meaning comes from expected assembler errors.

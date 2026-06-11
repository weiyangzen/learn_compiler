# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-cet-shstk-inval.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-cet-shstk-inval.s`
Purpose: negative CET shadow-stack gating test. Important items are `.arch .shstk` then `.arch .noshstk`, with `incsspd` and `rdsspd` repeated to ensure they become illegal after disabling the feature. Integration role is validating arch-flag state transitions; risk/study note: narrow but important for preventing stale feature-enable state in the assembler.

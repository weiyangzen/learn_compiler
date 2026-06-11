# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cet-shstk-inval.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cet-shstk-inval.s`
Purpose: negative gating test for CET shadow-stack instructions. It mirrors the IBT file by enabling `.shstk`, issuing `incsspd` and `rdsspd`, then disabling with `.noshstk` and repeating. Integration role is ISA state management.

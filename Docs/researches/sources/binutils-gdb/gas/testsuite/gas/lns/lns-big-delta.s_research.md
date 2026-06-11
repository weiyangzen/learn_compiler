# Research: sources/binutils-gdb/gas/testsuite/gas/lns/lns-big-delta.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/lns/lns-big-delta.s`
Purpose: debug line program test for large address deltas. Important symbols/config: `.file`, successive `.loc`, two `nop`s, and `.space 75000` between line records. Dependencies/integration: checks GAS DWARF line-state emission when line-table address advances exceed small encodings. Risks/study notes: there is no ISA-specific logic beyond `nop`; the big gap is the whole point.

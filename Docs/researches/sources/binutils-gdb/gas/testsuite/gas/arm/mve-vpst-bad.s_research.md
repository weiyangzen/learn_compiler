# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpst-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpst-bad.s`
Negative meta-test for the VPST/IT machinery itself: mismatched `vpst` masks, predicated instructions without a controlling VPST, IT blocks around wrong instruction classes, and non-MVE instructions under VPST. This is a high-value parser-state test because it targets control-flow of the assembler’s predicate context rather than any single opcode.

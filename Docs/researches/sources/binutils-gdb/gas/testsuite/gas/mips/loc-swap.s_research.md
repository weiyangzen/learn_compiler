# Research: sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap.s`
Purpose: broader DWARF-2 location test for branch swapping across `jr`, `jalr`, and `jal` patterns. Important symbols are `.loc` markers at each move/jump pair and label `bar`; risk is that reordering of delay-slot instructions can desynchronize source locations from final instruction order.

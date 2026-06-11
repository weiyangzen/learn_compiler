# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vddup-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vddup-bad.s`
Reject-list for `vddup/vdwdup` using unsupported types, bad stride immediates, forbidden `sp/pc` operands, and illegal IT/VPST predication. It protects the indexed-duplication parser, where immediate step values are easy to overaccept.

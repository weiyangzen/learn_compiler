# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddlv-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddlv-bad.s`
Reject-list for long vector reduction `vaddlv`/`vaddlva`, testing bad types, bad accumulator/source GPR choices, `sp` misuse, and illegal IT/VPST conditioning. It documents that these reducers have a narrow legal signature: scalar GPR accumulator plus `q` source, only certain widths.

# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabav-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabav-bad.s`
Reject-list for `vabav` horizontal absolute-difference accumulate, covering invalid element types, forbidden destination registers (`r13`, `r15`), illegal IT use, and broken `vpst`/`t` suffix combinations. This guards the reducer instruction’s stricter operand and predication rules.

# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpnot-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vpnot-bad.s`
Tiny reject-list proving `vpnot` cannot be IT-conditioned and must use VPST predication if predicated at all. The file specifically stresses duplicate/illegal condition-suffix usage.

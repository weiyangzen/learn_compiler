# Research: sources/binutils-gdb/gas/testsuite/gas/mips/eret-1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/eret-1.s`
Hazard/reordering test around `eret` and `deret`, mixing branches before/after them and toggling `.set noreorder`. It checks that GAS treats exception-return instructions with the required scheduling restrictions.

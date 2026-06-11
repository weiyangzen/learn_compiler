# Research: sources/binutils-gdb/sim/testsuite/sh/fcnvsd.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fcnvsd.s`
Purpose: validates single-to-double conversion and round-trip back to single. Important flow is `fldi1 -> fpul -> fcnvsd -> fcnvds -> fr1`, followed by an equality compare with the original `fr0`. Integration role is conversion-path correctness across FPSCR modes.

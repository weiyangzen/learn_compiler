# Research: sources/binutils-gdb/sim/testsuite/bfin/lsetup.s

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lsetup.s`
Comprehensive `LSETUP` stress test covering one-instruction loops, two-instruction loop bodies with pointer increments, jump-to-end behavior, nested reuse of `LC0`/`LC1`, and pointer advancement through `_buf`. It relies heavily on `loadsym`, `imm32`, `fail`, and local labels `.L1`..`.L9`; notable checks include `I0` advancing by `0x50` after two stores per iteration and `R7 == 10` in the jump-to-end case. Integration-wise this is a central simulator loop-control regression, and the main study note is that later checks are compact enough to be slightly opaque, so label/flag lifetime matters a lot when modifying it.

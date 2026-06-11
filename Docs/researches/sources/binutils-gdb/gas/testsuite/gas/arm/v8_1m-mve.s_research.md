# Research: sources/binutils-gdb/gas/testsuite/gas/arm/v8_1m-mve.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/v8_1m-mve.s`
Mixed MVE/VFP fixture using `vstmia/vldmia`, `vpush/vpop`, `vpst`, `vstrwt.u32`, FPSCR store syntax, scalar `vstr/vldr`, and wide `s`/`d` register lists. It tests acceptance of ARMv8.1-M/MVE syntax, including cases the comment says historically triggered false errors for `vpush/vpop {s0-s31}`.

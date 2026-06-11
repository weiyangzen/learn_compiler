# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p.s`
Purpose: loads 32-bit memory words into pointer registers using `[P]`. Important symbols are the raw pointer destinations (`P1/P2/P4/P5/FP`) and the unusual use of pointer regs as plain 32-bit data sinks; integration role is pointer-load semantics, with little coverage of update modes or alignment faults.

# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm.s`
Purpose: post-decrement word loads `[P--]` across `P1-P5`, `FP`, and `SP`, with `I0/I2` preserving original `P3/SP`. Integration role is address-update regression for word loads, and the main study note is that exact expected values are tied to both initial offsets and little-endian table layout, so failures can be either data or pointer-step bugs.

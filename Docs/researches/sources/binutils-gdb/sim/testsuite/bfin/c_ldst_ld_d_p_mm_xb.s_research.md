# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm_xb.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm_xb.s`
Purpose: post-decrement signed-byte loads `B [P--] (X)`, checking sign extension from bytes like `0x94`, `0xCD`, and `0x83`. Integration role is the `xb` decode/execution path for decrementing loads; main risk is readability, because the expected negatives depend on hidden byte positions inside the `.dd` words.

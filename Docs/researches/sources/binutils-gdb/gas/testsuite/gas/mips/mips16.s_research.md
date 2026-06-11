# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16.s`
Primary baseline corpus for classic MIPS16 instruction-set assembly. Important pieces are the `ldst` macro, data labels `data1/data2`, branch targets, and broad coverage of loads/stores, arithmetic, shifts, branches, `entry/exit`, and relocation-bearing `la/dla` forms. Its role is broad opcode and macro coverage for GAS’s MIPS16 backend; risks are numerous, but the most interesting study points are SP-relative forms, branch-distance handling, and where macros turn into multi-instruction sequences.

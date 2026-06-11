# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-warn-branch-delay.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-warn-branch-delay.s`
Purpose: focused delay-slot test for `jalrs` with candidate slot instructions like `and`, `swr`, `swl`, `mul`, `sltu`, `add`, and `sub`. Integration role is ensuring fixed-size call-delay slots reject or warn on instructions that would require unsuitable encodings or macros.

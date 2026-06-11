# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-relax.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-relax.s`
Purpose: comprehensive branch/jump relaxation test over near and far targets (`test`, `test2`, `test3`) with many 16-bit and 32-bit branch spellings, conditional `insn32` paths, and large `.skip` gaps. Integration role is core relaxation coverage for microMIPS; risk is reach calculation, instruction-size selection, and preserving delay-slot semantics while relaxing.

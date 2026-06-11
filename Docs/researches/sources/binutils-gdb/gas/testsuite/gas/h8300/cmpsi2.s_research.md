# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/cmpsi2.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/cmpsi2.s`
Purpose: real libgcc helper implementation for 32-bit compare on H8/300, not just a mnemonic sampler. Symbols/config: `___cmpsi2`, local labels `.L2`..`.L5`, word compares over `r0`..`r3`, returns constants in `r0`. Dependencies/integration: useful for testing ordinary control flow, comparisons, and calling-convention-friendly assembly. Risks/study: branch structure suggests a three-way compare helper; understanding return codes is more useful here than raw opcodes.

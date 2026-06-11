# Research: sources/binutils-gdb/gas/testsuite/gas/mips/at-1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/at-1.s`
Extensive `$at` register override test for load/store macro expansion. By repeatedly changing `.set at=<reg>` and using offsets that force macro sequences, it validates whether GAS honors alternate assembler-temporary choices without clobbering live operands.

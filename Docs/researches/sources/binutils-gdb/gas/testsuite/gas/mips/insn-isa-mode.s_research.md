# Research: sources/binutils-gdb/gas/testsuite/gas/mips/insn-isa-mode.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/insn-isa-mode.s`
ISA-mode bit test where non-microMIPS code takes `la $3,test2+2`, then `.set micromips` defines `test2`. It checks whether symbol addresses encode ISA mode correctly when referenced from another mode.

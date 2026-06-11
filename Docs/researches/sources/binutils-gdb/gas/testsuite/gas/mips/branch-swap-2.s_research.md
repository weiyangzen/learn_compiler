# Research: sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap-2.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap-2.s`
microMIPS branch-delay swapping test built with `.rept count` to create distance and then a final `j ext`. It likely checks that an `addu` is or is not swapped into a jump delay slot after a large repeated block.

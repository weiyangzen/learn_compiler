# Research: sources/binutils-gdb/gas/testsuite/gas/mips/24k-branch-delay-1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-branch-delay-1.s`
MIPS 24K scheduler test ensuring a store is not moved into a branch delay slot. The sequence sets up multiple `sw` operations before `beq`; integration role is assembler reordering hazard logic, with the main risk being dependence on `.set reorder` default behavior.

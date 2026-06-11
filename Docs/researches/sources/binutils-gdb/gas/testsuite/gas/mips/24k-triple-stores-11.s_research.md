# Research: sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-11.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-11.s`
Triple-store test for `%gp_rel` addressing after unrelated ALU ops. It checks whether store grouping logic respects GP-relative relocations instead of plain base+offset stores; the relocation-bearing operands are the key symbols.

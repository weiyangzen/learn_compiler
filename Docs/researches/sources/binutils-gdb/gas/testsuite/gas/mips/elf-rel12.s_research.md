# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel12.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel12.s`
Small test combining `lui %hi(l2)`, `la l1`, and `addiu %lo(l2)` with a large `.space` gap before data definitions. It likely verifies that mixed pseudo/manual materialization and forward data labels yield correct relocations.

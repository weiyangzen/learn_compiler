# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`
Purpose: generator script that parses `opcodes/sh-opc.h` and emits per-architecture assembly inventories. Symbols/config: extracts `arch_*_up` inheritance, instruction comment blocks, rewrites placeholders (`<REG_N>`, `<imm>`, DSP regs, PC-relative disps), builds ancestry closure, and writes `*.s` files with introduced/inherited sections. Dependencies/integration: depends on `sh-opc.h` comment/initializer formatting; central to maintaining generated SH tests. Risks/study: parsing is regex-heavy and format-fragile, but comments explain the workflow well.

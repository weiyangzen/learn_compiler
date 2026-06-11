# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-pushp-popp-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-pushp-popp-inval.s`
Negative tests proving `pushp/popp` are not legal on 32-bit registers or memory operands; role is validating restricted operand classes for the new stack ops; risk is parser accepting them as normal `push/pop`.

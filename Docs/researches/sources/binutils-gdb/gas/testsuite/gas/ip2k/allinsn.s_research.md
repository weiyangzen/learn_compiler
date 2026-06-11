# Research: sources/binutils-gdb/gas/testsuite/gas/ip2k/allinsn.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ip2k/allinsn.s`
Purpose: broad IP2K opcode corpus covering jumps/calls, bit ops, ALU immediate/register forms, stack ops, memory ops, and system/control instructions. Dependencies/integration: meant as an acceptance/encoding sweep rather than a runnable program, with many globals marking instruction families. Risks/study notes: repeated boundary immediates and address operands are the high-value parts; there is little structural context beyond one label per mnemonic family.

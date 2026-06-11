# Research: sources/binutils-gdb/gas/testsuite/gas/mips/llpscp-64.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/llpscp-64.s`
Purpose: 64-bit counterpart to `llpscp-32.s`, using `lldp/scdp` with the same operand patterns. Integration role is verifying that 64-bit pair-atomic pseudos behave like the 32-bit forms except for opcode family; risk is only ISA-width-specific parsing or expansion differences.

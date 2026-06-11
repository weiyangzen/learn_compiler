# Research: sources/binutils-gdb/gas/testsuite/gas/i386/raoint.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/raoint.s`
Checks 32-bit RAO-INT mnemonics `aadd/aand/aor/axor` in AT&T and Intel forms; important configuration is the syntax switch plus memory-destination/register-source operand patterns; this integrates with opcode-table and operand-order parsing for new APX/RAO-INT encodings; risk is accepting wrong operand order or width.

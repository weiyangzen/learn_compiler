# Research: sources/binutils-gdb/gas/testsuite/gas/mt/allinsn.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/allinsn.s`
Purpose: positive smoke test enumerating the mt target’s instruction set. Symbols/config: one global label per mnemonic, minimal operands/immediates, tiny `.data` symbol `foodata`. Integration role: ensures parser/opcode tables accept the full baseline ISA and common aliases/register forms. Risks/study: useful as an opcode catalog; no control-flow or semantic validation beyond assembly success.

# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textinsnxop.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsnxop.s`
Purpose: multiple custom instructions sharing encoding but different syntaxes. Important symbols/config: four `.extInstruction` definitions (`SYNTAX_3OP/2OP/1OP/NOP`) all at opcode `7,0x21`. Dependencies: syntax disambiguation by declared mnemonic, not encoding alone. Integration role: proves GAS can host several extension mnemonics over same bit pattern. Risks/study: important for extension API flexibility.

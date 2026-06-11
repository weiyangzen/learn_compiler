# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badinsn.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badinsn.s`
Purpose: negative test for unknown mnemonic rejection. Symbols/config: single bogus instruction `addcrap R1,R2,R3`. Integration role: confirms assembler emits an error for nonexistent opcodes. Risks/study: isolates mnemonic lookup only.

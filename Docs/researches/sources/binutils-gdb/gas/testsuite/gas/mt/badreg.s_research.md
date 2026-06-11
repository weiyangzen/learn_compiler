# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badreg.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badreg.s`
Purpose: negative register-name test. Symbols/config: `add R16,R10,R9` where `R16` is out of range. Integration role: register file bounds checking. Risks/study: distinguishes illegal register number from bad mnemonic/syntax.

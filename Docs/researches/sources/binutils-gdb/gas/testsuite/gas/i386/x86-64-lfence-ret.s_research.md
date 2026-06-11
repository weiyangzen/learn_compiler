# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-lfence-ret.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-lfence-ret.s`
Purpose: enumerates return encodings relevant to LFENCE/RET handling. Important items: `retw`, `ret`, immediate-return forms, and `data16 rex.w ret`. Integration role: return-pattern coverage for mitigation logic. Risks/study notes: shows that “return” is not a single byte pattern in x86-64.

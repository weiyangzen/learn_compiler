# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-7.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-7.s`
Purpose: focused optimization matrix for ZMM-only EVEX logical/sub instructions. Important items: repeated zeroing/subtract idioms across `%zmm15/%zmm16/%zmm17` with and without masks. Integration role: EVEX register-number and zeroing optimization behavior. Risks/study notes: intentionally narrow; good for debugging a single encoding family.

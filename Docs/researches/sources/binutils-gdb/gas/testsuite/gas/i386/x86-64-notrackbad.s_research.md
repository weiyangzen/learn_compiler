# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-notrackbad.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-notrackbad.s`
Purpose: negative `notrack` tests. Important items: direct symbol call/jmp and illegal mixing with `fs` segment prefix in both orders and syntaxes. Integration role: prefix applicability rejection. Risks/study notes: complements `x86-64-notrack.s` by showing that `notrack` is restricted to indirect control transfers.

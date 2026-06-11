# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-pseudo.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-pseudo.s`
Purpose: rejects unsupported displacement pseudo-prefix use in 64-bit mode. Important items: `{disp16}` on `%ebp`/`%rbp` memory references. Integration role: pseudo-prefix validation. Risks/study notes: very focused test for an encoding-control pseudo that should not be honored here.

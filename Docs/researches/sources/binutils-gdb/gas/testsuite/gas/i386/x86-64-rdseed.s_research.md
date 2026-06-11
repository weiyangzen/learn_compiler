# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-rdseed.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-rdseed.s`
Purpose: positive coverage for `rdseed`. Important items: 16/32/64-bit destinations on low and high registers, mirrored in Intel syntax. Integration role: same style as `rdrnd` but for RDSEED. Risks/study notes: the Intel half uses `bx/ebx/rbx` while the AT&T half uses `%ax/%eax/%rax`; that is enough to exercise multiple encodings.

# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-insertps.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-insertps.s`
Purpose: optimization coverage for `insertps`/`vinsertps`. Important items: varied immediates, memory sources, high XMM regs `%xmm17/%xmm18/%xmm19`, and destination/source permutations. Integration role: immediate folding and register-prefix selection. Risks/study notes: immediate values are chosen to exercise nontrivial control-bit patterns.

# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-4.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-4.s`
Purpose: verifies `{nooptimize}` disables shrinking/canonicalization. Important items: scalar `testl` and several vector logical/move ops with explicit no-optimize pseudo. Integration role: opt-out path for the optimizer. Risks/study notes: very useful as a control case against `optimize-2/3`.

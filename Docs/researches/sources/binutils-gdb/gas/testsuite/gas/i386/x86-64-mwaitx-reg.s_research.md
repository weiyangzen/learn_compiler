# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mwaitx-reg.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mwaitx-reg.s`
Purpose: systematic register-matrix coverage for `monitorx` and `mwaitx`. Important items: `.irp` over low and high registers to permute each operand position. Integration role: register-class/REX handling validation. Risks/study notes: macro-generated breadth is the point; no Intel syntax half here.

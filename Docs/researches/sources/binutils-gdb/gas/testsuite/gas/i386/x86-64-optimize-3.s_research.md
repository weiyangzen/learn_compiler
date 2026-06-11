# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-3.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-3.s`
Purpose: more optimization checks focused on TEST shrinking, self-AND/OR idioms, sign-extension aliases, and EVEX move choices. Important items: `.irp` over `test`, `{evex} test`, `ctestc`; many register classes including `%r22*`; `movsb/movsw/movsl/movsxd`; and a subset of the vector move/logical matrices. Integration role: optimization and alias canonicalization. Risks/study notes: combines scalar and vector canonicalization in one file, so keep those concerns separate.

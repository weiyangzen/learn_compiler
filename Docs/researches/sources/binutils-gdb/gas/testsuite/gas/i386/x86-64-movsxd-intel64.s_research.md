# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movsxd-intel64.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movsxd-intel64.s`
Purpose: positive Intel64-specific `movslq/movsxd` coverage. Important items: valid `%eax -> %rcx`, memory-to-`%rcx`, and also narrower `movsxd` forms into `%ecx/%cx`, mirrored in Intel syntax. Integration role: feature-flavor acceptance test. Risks/study notes: this file is mainly about GAS policy for Intel64 aliases, not generic architectural pedagogy.

# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-invpcid.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-invpcid.s`
Purpose: positive coverage for `invpcid` in 64-bit mode. Important items: AT&T `invpcid (%rax), %rdx` and Intel `invpcid rdx,[rax]` / `oword ptr`. Integration role: operand acceptance and memory-size handling for the valid form. Risks/study notes: useful contrast with the invalid descriptor-family tests.

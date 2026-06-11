# Research: sources/binutils-gdb/gold/testsuite/i386_mov_to_lea2.s

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/i386_mov_to_lea2.s`
Purpose: variant of the GOT-relaxation case with `foo` local instead of global. Integration is to test whether symbol binding affects `movl foo@GOT(%ecx), %eax` conversion in `bar`. Risk/study: visibility/binding differences are the entire variable here.

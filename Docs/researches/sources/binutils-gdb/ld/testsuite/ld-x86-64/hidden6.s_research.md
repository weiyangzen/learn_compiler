# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden6.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden6.s`
Purpose: tests direct data load `mov foo(%rip), %eax` from hidden symbol `foo`. Integration role is relocation choice for hidden data accesses without GOT indirection. Risk/study note: if `foo` is undefined, the relocation semantics are the interesting failure path.

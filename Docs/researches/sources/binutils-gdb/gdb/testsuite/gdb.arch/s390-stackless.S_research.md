# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-stackless.S

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-stackless.S`
Purpose: s390 assembly that deliberately uses an invalid stack pointer and link register to test stackless/unwinder behavior. Key behavior is `la %r15,3(0,0)`, `la %r14,1(0,0)`, then executing code outside any function before `st %r15,0(%r15)` and `br %r14`; this is designed to stress frame discovery, not to be a valid program.

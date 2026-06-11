# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ifunc.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ifunc.s`
Purpose: small PLT/IFUNC typing test distinguishing a `@gnu_indirect_function` target from a normal function. Important symbols/config: globals `foo`, `bar`, local `ifunc`, `normal`, `jmp ...@PLT`; integration role: exercises symbol type propagation into PLT references; risks/study notes: compact but important because it isolates IFUNC type annotation from relocation-expression complexity.

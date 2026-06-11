# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden2.s`
Purpose: tests direct `call foo` with `foo` declared weak and hidden. Integration role is verifying direct-call relocation choice for hidden weak symbols. Risk/study note: undefined weak hidden calls are a corner case for link-time diagnostics/relaxation.

# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/nogot1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/nogot1.s`
Purpose: function `foo` returns address of local function `bar` via `leaq bar(%rip), %rax`. Integration role is verifying direct RIP-relative function address use without GOT. Risk/study note: local-definition case should never need PLT/GOT indirection.

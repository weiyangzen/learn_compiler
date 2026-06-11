# Research: sources/binutils-gdb/ld/testsuite/ld-sh/weak1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/weak1.s`
SH weak-symbol resolution test. It defines data `d0`, global/weak symbol `w0`, then function `f` loads the address stored at `.L3` where `.long w0` is emitted. Integration role is verifying how a defined symbol behaves once marked weak and referenced through data relocations. Study note: because `w0` is also defined locally, this is not an undefined-weak nulling case.

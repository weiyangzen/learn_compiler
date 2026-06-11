# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14a.s`
Caller-side hidden declaration test: `bar` calls `foo`, then marks `foo` hidden but leaves definition elsewhere. Integration role is checking relocation choice when a call target is hidden and later resolved to IFUNC. Study note: visibility is declared in a separate translation unit from the definition.

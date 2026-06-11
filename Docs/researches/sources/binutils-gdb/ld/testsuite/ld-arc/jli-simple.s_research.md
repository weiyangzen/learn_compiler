# Research: sources/binutils-gdb/ld/testsuite/ld-arc/jli-simple.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arc/jli-simple.s`
Minimal ARC JLI example. `test` calls `__jli.foo` and `__jli.bar`, and a COMDAT `.jlitab` section provides branch stubs to local functions. Integration role is baseline JLI relocation/table behavior. Study note: good small reference before reading the overflow case.

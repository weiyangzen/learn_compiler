# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/func-sym-hash-opt.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/func-sym-hash-opt.s`
Executable-side caller `main` that `bl dec`. It depends on `func-in-so.s` for the definition. Integration role is likely testing function symbol hash-table or PLT optimization behavior. Risk/study: very small, so link mode drives most interesting behavior.

# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-5-local.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-5-local.s`
Local IFUNC call plus GOT load of `foo` from startup aliases. It tests both call and address lookup for a non-global IFUNC. Study note: local binding may permit more aggressive local resolution than the global counterpart.

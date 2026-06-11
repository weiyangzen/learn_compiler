# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-start.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-start.s`
Minimal `_start` root containing `nop`. It is a liveness anchor for `--gc-sections` tests. Integration role is to keep one section alive while other inputs may be discarded. Study note: behavior is entirely about section graph roots.

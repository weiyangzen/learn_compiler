# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-ie.s`
Minimal TLSDESC-to-IE relaxation candidate. It accesses `var` through TLSDESC, then adds `tpidr_el0` and loads from the result. Integration role is basic descriptor relaxation coverage. Study note: one oddity is `blr x1` after loading into `x17`, which may be intentional for bug reproduction or harness assembly behavior.

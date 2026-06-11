# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-large-gd-ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-large-gd-ie.s`
Large-model TLSGD-to-IE relaxation candidate. It forms a GOT base from `.Lgot`, uses `tlsgd_g1/g0_nc`, calls `__tls_get_addr`, then loads from the returned address. Integration role is large-model GD relaxation coverage.

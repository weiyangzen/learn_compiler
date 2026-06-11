# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-large-ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-large-ie.s`
Large-model Initial Exec TLS access. It builds a GOT base from `.Lgot`, loads a `gottprel` entry using `g1/g0_nc` slices, adds `tpidr_el0`, then uses the address. Integration role is IE large-model relocation coverage.

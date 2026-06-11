# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsle.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsle.s`
TLS Local Exec GC fixture with both global and local TLS vars and four LE add forms each (`lo12`, `hi12`, shifted `hi12`, `lo12_nc`). Integration role is checking that GC preserves relocation-bearing live code across LE variants. Study note: comments enumerate relocation kinds explicitly.

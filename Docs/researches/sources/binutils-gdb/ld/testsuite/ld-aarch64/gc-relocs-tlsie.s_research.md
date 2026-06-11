# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsie.s`
TLS Initial Exec GC fixture. It defines global/local TLS vars and loads GOTTPREL entries with `adrp`/`ldr`. Integration role is GC correctness for TLS IE relocations. Study note: no actual dereference after the GOT load, because relocation retention is the focus.

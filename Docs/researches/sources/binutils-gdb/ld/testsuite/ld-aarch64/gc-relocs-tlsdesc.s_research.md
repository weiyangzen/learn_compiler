# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsdesc.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsdesc.s`
TLS Descriptor relocation GC fixture defining global and local TLS vars and two descriptor access sequences. It exercises `:tlsdesc`, `:tlsdesc_lo12`, `.tlsdesccall`, and `blr`. Integration role is ensuring GC and relocation retention work for both global and local TLSDESC forms. Study note: comments map each instruction to relocation types.

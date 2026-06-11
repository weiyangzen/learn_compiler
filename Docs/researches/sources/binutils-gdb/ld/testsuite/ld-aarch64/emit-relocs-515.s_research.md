# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-515.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-515.s`
TLS General Dynamic large-model relocation fixture. It builds a GOT base from `.Lgot`, uses `movz #:tlsgd_g1:` then calls `__tls_get_addr`. Integration role is emitting large-model TLSGD slice relocations. Risk/study: the call/nop pattern is the usual relaxation target shape.

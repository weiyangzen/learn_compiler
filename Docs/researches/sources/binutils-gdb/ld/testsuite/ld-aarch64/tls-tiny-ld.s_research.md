# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-ld.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-ld.s`
Tiny-model TLS Local Dynamic emitter using `adr x0, :tlsldm:dummy`. Integration role is raw emission of `BFD_RELOC_AARCH64_TLSLD_ADR_PREL21`. Study note: no `__tls_get_addr` call is needed to observe the relocation.

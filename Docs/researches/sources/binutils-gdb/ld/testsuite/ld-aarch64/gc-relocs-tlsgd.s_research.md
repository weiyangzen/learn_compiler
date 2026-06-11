# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsgd.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsgd.s`
TLS General Dynamic GC fixture for global and local TLS vars. It uses `:tlsgd:` plus `__tls_get_addr` calls. Integration role is checking GC treatment of TLSGD relocs and associated call edges. Risk/study: comments contain one small typo (`tldgdvar`) but intent is clear.

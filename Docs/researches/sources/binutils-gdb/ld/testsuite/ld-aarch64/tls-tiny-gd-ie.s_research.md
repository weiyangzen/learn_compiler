# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-gd-ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-gd-ie.s`
Tiny-model TLSGD access to external `var` using `adr x0, :tlsgd:var` and `__tls_get_addr`. Integration role is tiny TLSGD emission and IE-relaxation candidate. Risk/study: no local definition means weaker relaxation opportunities.

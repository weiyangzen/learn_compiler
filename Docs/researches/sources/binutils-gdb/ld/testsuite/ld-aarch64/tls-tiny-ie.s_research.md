# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-ie.s`
Tiny-model Initial Exec TLS access to local `v1` using `ldr x0, #:gottprel:v1`. Integration role is emission and possible IE-to-LE relaxation coverage for the tiny model. Risk/study: tiny IE uses a distinct syntax from page-based IE.

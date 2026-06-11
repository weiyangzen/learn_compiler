# Research: sources/binutils-gdb/ld/testsuite/ld-arc/tls_ie-01.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arc/tls_ie-01.s`
ARC TLS Initial Exec fixture with `.tls_common foo` and `.tls_common bar`, then `ld ... @foo@tlsie` and `@bar@tlsie`. Integration role is IE relocation emission against TLS commons. Study note: `.tls_common` itself is a target-relevant feature here.

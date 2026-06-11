# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsget.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsget.s`
Tests both pcrel and classic GD calls to `__tls_get_addr`, then calls an IFUNC `fun` via notoc and normal call. Purpose is interaction of TLS calls with IFUNC/notoc machinery.

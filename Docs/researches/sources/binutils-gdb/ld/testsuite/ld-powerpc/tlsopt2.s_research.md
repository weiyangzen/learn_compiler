# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt2.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt2.s`
Another negative case: two arg-setup instructions can feed one old-style `__tls_get_addr` call, so linker should not optimize. Purpose is ambiguity detection.

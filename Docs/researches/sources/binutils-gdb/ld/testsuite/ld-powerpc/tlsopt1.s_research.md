# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt1.s`
Documented negative optimization testcase: one GD arg-setup instruction feeds two old-style `__tls_get_addr` calls without markers, so no TLS relaxation should occur. Study comments; they define the intended non-optimization rule.

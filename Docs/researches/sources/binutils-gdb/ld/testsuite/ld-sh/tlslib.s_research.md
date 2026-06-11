# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlslib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlslib.s`
Shared-library TLS provider for SH tests. It defines `.tdata` globals `sG1`..`sG8` and a dummy `__tls_get_addr` function returning immediately. Integration is supplying external TLS symbols plus a resolvable PLT target for GD/LD sequences in other SH TLS tests. Study note: `__tls_get_addr` correctness is irrelevant here; only symbol and relocation plumbing matter.

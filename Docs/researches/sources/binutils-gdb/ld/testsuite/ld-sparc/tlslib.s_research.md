# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlslib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlslib.s`
SPARC shared TLS provider and dummy resolver. It defines `.tdata` globals `sG1`..`sG8` and a trivial `__tls_get_addr` that immediately returns. Integration is to back TLS PIC/PIE tests with external symbols and a resolvable call target. Risk/study: the function body is intentionally irrelevant.

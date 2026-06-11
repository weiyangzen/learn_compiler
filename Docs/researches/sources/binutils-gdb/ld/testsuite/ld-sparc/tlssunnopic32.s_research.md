# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunnopic32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunnopic32.s`
32-bit non-PIC Solaris-style TLS test. It computes `_GLOBAL_OFFSET_TABLE_` directly, then exercises IE on global/hidden/local TLS vars plus LE for local and hidden vars, including direct `%g7` memory access. Integration role is non-PIC TLS relocation handling. Risk/study: because there is no `__tls_get_addr`, this file isolates IE and LE models only.

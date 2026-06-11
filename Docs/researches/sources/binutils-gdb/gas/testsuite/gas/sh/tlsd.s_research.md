# Research: sources/binutils-gdb/gas/testsuite/gas/sh/tlsd.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/tlsd.s`
Purpose: SH dynamic TLS model test with PIC prologue. Important symbols/config: `.tdata` symbols `foo/bar/baz`, function `fn`, relocations `@TLSGD`, `@TLSLDM`, `@DTPOFF`, `__tls_get_addr@PLT`, GOT base in `.L3`. Dependencies/integration: ABI-heavy coverage for dynamic TLS sequence generation and mixed local/global TLS references. Risks/study notes: instruction ordering around `jsr` delay slots and GOT-base arithmetic is part of the tested contract.

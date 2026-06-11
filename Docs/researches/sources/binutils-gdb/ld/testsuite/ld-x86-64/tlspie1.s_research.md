# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlspie1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlspie1.s`
Purpose: PIE-style `_start` mixes IE (`@GOTTPOFF`), LE (`@TPOFF`), LD (`@TLSLD`/`@DTPOFF`), and GD (`@TLSGD`) accesses to five local TLS symbols, with stub `__tls_get_addr`. Integration role is end-to-end relocation coverage for TLS in PIE executables. Study note: this is a compact summary of all major TLS models in one function.

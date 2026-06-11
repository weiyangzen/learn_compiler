# Research: sources/binutils-gdb/gas/testsuite/gas/csky/v2_tls_gd.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/csky/v2_tls_gd.s`
Purpose: positive TLS general-dynamic sequence using `xxx@TLSGD32`, `grs`, GOT/PLT addressing, and `__tls_get_addr@PLT`. Integration role: relocation suffix parsing and expected compiler-style TLS stub emission. Study note: this is a realistic codegen pattern, not synthetic syntax only.

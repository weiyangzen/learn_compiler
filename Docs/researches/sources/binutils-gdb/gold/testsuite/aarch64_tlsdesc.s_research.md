# Research: sources/binutils-gdb/gold/testsuite/aarch64_tlsdesc.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_tlsdesc.s`
Small TLSDESC test fragment: `test` uses `adrp`, `ldr`, `add`, `.tlsdesccall`, and `blr` against TLS symbol `var` in `.tbss`. It exercises `R_AARCH64_TLSDESC_*` relocation synthesis and descriptor addressing; study the paired `adrp/ldr/add` sequence as the expected ABI shape.

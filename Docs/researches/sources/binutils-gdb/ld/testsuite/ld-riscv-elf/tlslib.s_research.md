# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/tlslib.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/tlslib.s`
Purpose: support object for TLS tests, defining a dummy `__tls_get_addr` that immediately returns. Integration role: satisfies the external symbol expected by GD sequences in `tls.s` without introducing unrelated behavior. Risk: none beyond ensuring the symbol exists with function type.

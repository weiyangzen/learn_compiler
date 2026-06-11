# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/ldr_1.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ldr_1.s`
One-line literal/addressing edge-case test: `ldr x1, bar + 0x100000`. It isolates expression folding and relocation selection for large symbol-relative offsets, useful as a minimal reproducer.

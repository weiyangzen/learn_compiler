# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-invalid-qualifiers.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-invalid-qualifiers.s`
Negative relocation-qualifier test: `ldrb x0, [x0, #:lo12:label]` uses the wrong destination width. It isolates size checking when relocation operators appear inside memory operands.

# Research: sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-3.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-3.s`
Purpose: another Alpha TLS misuse/ordering test. Important symbols/config: bare `__tls_get_addr` literal loads, missing operand loads before lituse, duplicated literal tags, and mismatched GD/LDM call annotations. Dependencies: TLS relocation/lituse validator. Integration role: checks that assembler tracks tag identity and required instruction ordering, not just presence of syntax. Risks/study: file is minimal but intentionally malformed in sequencing.

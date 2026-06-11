# Research: sources/binutils-gdb/gas/testsuite/gas/arm/cfi-pacbti-m.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/cfi-pacbti-m.s`
Purpose: DWARF CFI coverage for PACBTI-M authenticated return state. Important symbols/config: `.arch_extension pacbti`, PAC/BTI-related `.eabi_attribute`s, `.cfi_register ra_auth_code, ip`, push/pop with `.cfi_offset/.cfi_restore`. Dependencies: CFI directive handling plus PAC-specific register numbering. Integration role: ABI/debugging-tooling regression, not opcode validation alone. Risks/study: line `ra_auth_code` mapping is the key novelty.

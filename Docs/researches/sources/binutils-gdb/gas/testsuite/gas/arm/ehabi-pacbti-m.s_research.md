# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ehabi-pacbti-m.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ehabi-pacbti-m.s`
Purpose: EHABI and CFI interaction with PACBTI-M. Important symbols/config: `.fnstart/.fnend`, `.pacspval`, `pac/aut`, `.save`, `.cfi_*` directives and `ra_auth_code` register 143. Dependencies: EHABI unwind directives, DWARF CFI, PAC-aware return-address auth metadata. Integration role: debug/unwind tooling regression rather than pure ISA test. Risks/study: stack state and restore directives are the real payload.

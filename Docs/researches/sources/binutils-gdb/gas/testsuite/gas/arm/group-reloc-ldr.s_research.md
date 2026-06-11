# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr.s`
Purpose: positive LDR-style group relocation coverage. Important symbols/config: legal `±4095` addends on `ldr/str/ldrb/strb` with external and local symbols. Dependencies: group relocation emission and unresolved-local handling. Integration role: linker-facing acceptance corpus. Risks/study: comments note local symbols should remain unresolved for linker, not assembler.

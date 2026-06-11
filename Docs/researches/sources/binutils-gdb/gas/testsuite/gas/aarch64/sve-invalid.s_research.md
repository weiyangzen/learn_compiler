# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-invalid.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-invalid.s`
Purpose: large negative-coverage SVE assembler test; nearly every line is intended to be rejected unless annotated `// OK`. It exercises operand class checking, register-number bounds, lane qualifiers, predicate forms, addressing modes, immediate encodings, alias handling, and prefixability boundaries across much of the SVE ISA. Dependencies/integration: raw GAS input for AArch64 SVE parsing; marked-valid lines define acceptance edges inside an otherwise invalid corpus. Risks/study notes: this file is a regression net for parser ambiguities and diagnostic drift; the `OK` lines are the key study anchors for valid ranges, especially around `movprfx`, loads/stores, shifts, bitmask immediates, and floating immediate forms.

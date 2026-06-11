# Research: sources/binutils-gdb/gas/testsuite/gas/arm/msr-imm.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/msr-imm.s`
Purpose: exhaustive immediate-form `msr` syntax coverage. Important symbols/config: many permutations of `APSR_*`, `CPSR_*`, and `SPSR_*` field combinations with same immediate. Dependencies: parser normalization of field-set order and duplicates. Integration role: strong syntax regression for status-register immediate writes. Risks/study: the massive combinatorial list is the point; all field-order permutations should parse equivalently.

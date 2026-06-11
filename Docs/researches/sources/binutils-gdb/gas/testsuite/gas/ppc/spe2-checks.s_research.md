# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/spe2-checks.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/spe2-checks.s`
Purpose: negative operand-validation suite for SPE2. Symbols/config: many invalid `.equ` values for UIMMs/fields/masks/offsets and matching intentionally bad `ev*` instructions. Integration role: enforces field-width, nonzero, alignment, and selector-range rules for SPE2. Risks/study: comments are effectively the operand constraint spec.

# Research: sources/binutils-gdb/sim/testsuite/bfin/add_sub_acc.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/add_sub_acc.s`
Purpose: Tests accumulator add/subtract side effects on `ASTAT`, especially that some forms should not set flags. Key items: repeated `A0 -= A1` / `A0 += A1`, manual `astat` presets, and expected status reads via `dbga`. Integration role: regression around accumulator-status coupling. Risks/study notes: comment says “A0 -= A1 doesn't set flags”; this is the core behavior under test.

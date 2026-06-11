# Research: sources/binutils-gdb/gas/testsuite/gas/tic4x/allopcodes.S

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/allopcodes.S`
Purpose: generated macro-driven exhaustive opcode/operand-permutation test for TIC3x/TIC4x. Important symbols/config: includes `opclasses.h`, uses many `*_CLASS` macros under feature flags like `TEST_C3X/TEST_C4X/TEST_ENH/TEST_IDLE2/TEST_LPWR`. Dependencies/integration: depends directly on the macro taxonomy in `opclasses.h` and acts as a broad assembler smoke suite. Risks/study notes: rebuild process is noted in comments; failures often indicate macro or opcode-table drift rather than a hand-coded test bug.

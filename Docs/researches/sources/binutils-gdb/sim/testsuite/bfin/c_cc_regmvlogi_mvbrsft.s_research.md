# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft.s`
Purpose: Tests `CC` established through `ASTAT` writes and logical/bit-test instructions, then consumed by conditional moves, branches, and rotates. Key items: initial `ASTAT = R0/R1`, `BITTST`-derived `CC`, branch split, then a rotate-focused second block. Integration role: combines status-register moves, logical flag setting, and branch/ccmov consumers. Risks/study notes: narrower than the `flagdreg` variants but good for logic-originated `CC` paths.

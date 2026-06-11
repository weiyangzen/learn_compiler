# Research: sources/binutils-gdb/sim/testsuite/mips/utils-r6.inc

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/utils-r6.inc`
- Purpose/config: compact assertion and operand-loading helpers for MIPS R6 suites, including integer, 64-bit, float, and double checks. It also provides the `GetPC` helper used by PC-relative instruction tests.
- Key symbols/deps/integration/risks: central macros are `fp_assert`, `r6ck_1r/2r/2dr/...`, `r6ck_2s/2d/3s/3d`; double checks emulate `dmfc1` with `mfhc1`/`mfc1`. This file is the backbone of all visible R6 tests; risk is that one macro bug fans out widely across many test files.

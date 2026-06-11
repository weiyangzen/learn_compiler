# Research: sources/binutils-gdb/sim/testsuite/bfin/cc-alu.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cc-alu.S`
Purpose: verify `CC = A0 op A1` compare semantics and the exact `ASTAT` bit patterns they produce. The important machinery is the macro stack: `CHECK_ASTAT`, `_acc_test`, `acc_test`, and `acc_ex_test`, plus the expected flag bundles (`_EQ`, `_POS_GT`, `_POS_LT`, `_NEG_GT`, `_NEG_LT`) and boundary definitions `MAX_POS`/`MAX_NEG`. Integration-wise this is a dense arithmetic-flag regression for accumulator compares, relying on `test.h`/`testutils.inc`; the main risk is that it asserts exact ASTAT encodings, not just boolean outcomes, so even small simulator flag bugs fail it immediately.

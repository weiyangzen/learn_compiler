# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft_sn.S

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft_sn.S`
Purpose: extends the previous `CC`-propagation scenario with pointer/index/modifier registers and accumulator side effects, mixing `ccmov`, branches, DAG updates, MACs, rotates, and `ASTAT`-based `CC` setup. Symbols/config: includes `test.h` for `_CC`, uses `INIT_*_REGS`, and verifies both general and pointer registers (`P1`, `P2`, `P4`). Dependencies/integration: depends on `test.h` plus `testutils.inc`; this is a broader architectural regression for control-flag use across register classes. Risks/study notes: good file for studying how `CC` interacts with non-DREG moves and DAG state; failures may reflect ordering hazards, not just compare logic.

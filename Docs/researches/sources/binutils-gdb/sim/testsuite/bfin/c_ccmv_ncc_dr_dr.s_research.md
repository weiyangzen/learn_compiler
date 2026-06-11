# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_dr_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_dr_dr.s`
Purpose: `IF !CC` counterpart to the DREG conditional-move test. Symbols/config: same move patterns as the `CC` file but with negated predicates and explicit `CC` toggles. Dependencies/integration: confirms that predicate inversion is implemented correctly rather than merely syntactically accepted. Risks/study notes: compare with the `CC` version to localize whether a failure is in predicate inversion or move execution itself.

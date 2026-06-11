# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_dr_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_dr_dr.s`
Purpose: verifies `IF CC` conditional moves between data registers under alternating `CC` states. Symbols/config: repeatedly flips `CC` with `CC = ! CC` and checks final register routing after cascaded moves. Dependencies/integration: pure control-dataflow regression for conditional move execution. Risks/study notes: because sources are reused after earlier moves, this tests read-after-write ordering as much as the move predicate itself.

# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lz_inc_dec.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lz_inc_dec.s`
Purpose: linear `I += M` / `I -= M` DAG behavior with `L=0`, plus `BREV` forms. Symbols/config: seeds `I*` with nontrivial high bits to show full-width arithmetic, then checks post-update addresses after normal and bit-reverse modes. Dependencies/integration: baseline for non-circular register-modifier addressing. Risks/study notes: helpful when diagnosing whether a bug is in circular wrap logic or in the raw `M` add/subtract path.

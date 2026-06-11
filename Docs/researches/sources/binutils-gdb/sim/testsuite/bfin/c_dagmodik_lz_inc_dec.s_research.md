# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lz_inc_dec.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lz_inc_dec.s`
Purpose: verifies that with `L=0` DAG immediate increments/decrements behave as plain linear address updates without circular wrapping. Symbols/config: only `I*` and `M*` matter here; the file alternates `+= 2/4` and `-= 2/4`. Dependencies/integration: baseline DAG behavior test for the non-circular case. Risks/study notes: this is the control case for the other DAG tests; if this fails, circular math is not the first place to look.

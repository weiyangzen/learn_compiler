# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lnz_imltbl.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lnz_imltbl.s`
Purpose: DAG immediate-modify coverage for `L!=0` when `I + step < B`, forcing wrap from below the base. Symbols/config: same `I/B/L/M` setup style, but bases and lengths are chosen to test underflow-style circular behavior. Dependencies/integration: complements the `>= B+L` file to cover the opposite wrap direction. Risks/study notes: useful when the simulator gets one wrap direction right and the other wrong.

# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_prot0.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_prot0.S`
Protection-exception regression for DAG0 single-issue data accesses under programmed CPLBs: it seeds several page mappings, enables `DMEM_CONTROL`, runs one supervisor-only illegal write from `int_15`, then user-mode tests illegal write, illegal read, dirty-page behavior, and one deliberately non-faulting DAG0 write. The important moving parts are the stateful `handler` contract (`P2`/`R2` fix current page permissions, `P3`/`R3` pre-arm the next page), `DCPLB_DATA0..5`, and the local memory sections at `0x800..0x7000` that supply concrete targets. This file integrates as a restart-and-reconfigure protection test for the simulator’s CPLB permission logic; the biggest risks are the state carried across tests and a few comments that no longer match the actual access pattern.

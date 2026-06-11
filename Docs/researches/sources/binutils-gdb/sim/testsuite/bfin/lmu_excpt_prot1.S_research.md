# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_prot1.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_prot1.S`
This is the DAG1/multi-issue companion to `lmu_excpt_prot0.S`: it uses `A0 = 0 || NOP || [ I1 ] = R1` or `R0 = [ I1 ]` to force accesses through DAG1 and checks `FAULT_DAG1` in `DCPLB_STATUS`. It shares the same stateful handler pattern, but additionally clears `DCPLB_FAULT_ADDR` and `DCPLB_STATUS` inside the handler before retrying, which makes later cases less dependent on stale status MMR contents. Integration-wise it is valuable because it checks privilege/permission faults under multi-issue DAG1 execution, and the main study note is that every case assumes the handler’s page rewrite is the mechanism that allows forward progress.

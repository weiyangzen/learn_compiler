# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_cplb_multiple1.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_cplb_multiple1.S`
This is the DAG1 analogue of `lmu_cplb_multiple0.S`: same CPLB aliasing strategy and pairwise coverage, but the faulting access is issued in a multi-issue form `A0 = 0 || NOP || [ I1 ] = R1`, and expected status bits use `FAULT_DAG1` instead of `FAULT_DAG0`. It depends on the same harness/MMR include stack plus accumulator register `A0`, with `handler` again clearing the selected CPLB entry through `P2` and re-executing the store. Study it as a pipeline-sensitive exception regression: it validates that DAG1 multi-issue memory ops still attribute multiple CPLB hits correctly, but it is just as brittle as the DAG0 version because every case is manually encoded.

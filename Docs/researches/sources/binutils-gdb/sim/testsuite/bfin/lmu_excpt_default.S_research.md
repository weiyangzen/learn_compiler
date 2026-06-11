# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_default.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_default.S`
Tests default protection behavior with CPLBs effectively out of the picture: supervisor mode (`EVT15 -> Supv`) checks DAG1 MMR write/read faults, then user mode checks DAG0 and DAG1 MMR accesses in both multi-issue and single-issue forms. Important local symbols are `EXCPT_PROTVIOL`, `handler`, and the `Xnn`/`Ynn` label pairs; `handler` captures `SEQSTAT`, `DCPLB_FAULT_ADDR`, `DCPLB_STATUS`, `RETX`, then skips the faulting instruction by writing `P2` into `RETX`. This file integrates as a baseline simulator privilege test for MMR protection, while the disabled `#if 0` scratch-SRAM cases and the label-skip recovery style are the main clues that coverage is partial and highly control-flow-sensitive.

# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_align.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_align.S`
Alignment-exception regression for LMU data accesses: it switches to user mode, then tests misaligned 16-bit and 32-bit loads/stores for both DAG0 and DAG1 using addresses `0x1000+1..3`, expecting `SEQSTAT == 0x24`, `DCPLB_FAULT_ADDR` to capture the bad address, and `RETX` to point at the exact faulting label. The only local recovery logic is in `handler`, which snapshots `SEQSTAT`, reads `DCPLB_FAULT_ADDR`, saves `RETX`, then fixes `I1` by copying aligned `P2` before `RTX`; `.section MEM_0x1000,"aw"` provides backing storage at the tested addresses. Its integration role is precise exception restart behavior for misalignment faults, and the main maintenance risk is that correctness depends on retry semantics and hard-coded label-based `CHECKREG_SYM` assertions.

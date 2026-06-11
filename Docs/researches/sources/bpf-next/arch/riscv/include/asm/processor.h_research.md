# Research: sources/bpf-next/arch/riscv/include/asm/processor.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/processor.h`
Core per-task CPU-state declarations and processor-facing helpers. Key content includes mmap window constants, `thread_struct` with integer/FPU/vector/envcfg/user-CFI state, vector-context flag bitfields, prefetch helpers using ZICBOP alternatives, `task_pt_regs`, `start_thread`, hartid lookup helpers, unaligned/tagged-address prctl entry points, and signal-stack minimum export. It integrates scheduler, trap, vector, and prctl subsystems; biggest study point is the dense `riscv_v_flags` contract for preemptible kernel vector state.

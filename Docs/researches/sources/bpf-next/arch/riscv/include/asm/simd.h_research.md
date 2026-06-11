# Research: sources/bpf-next/arch/riscv/include/asm/simd.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/simd.h`
Policy helper for whether kernel code may use vector/SIMD state. `may_use_simd()` rejects hardirq/NMI, coordinates with preemptible kernel vector state, and on non-vector builds always returns false. It depends on current-thread vector bookkeeping and IRQ/preempt state; study point is that “SIMD” here is really RISC-V vector usage, not a separate ISA class.

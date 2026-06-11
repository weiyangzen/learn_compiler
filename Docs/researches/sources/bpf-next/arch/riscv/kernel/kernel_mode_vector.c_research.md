# Research: sources/bpf-next/arch/riscv/kernel/kernel_mode_vector.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/kernel_mode_vector.c`
- Purpose: exported helpers and bookkeeping for in-kernel vector-register usage, including preemptive vector-context nesting support.
- Important symbols: `get_cpu_vector_context()`, `put_cpu_vector_context()`, `kernel_vector_begin()`, `kernel_vector_end()`, preemptive helpers like `riscv_v_context_nesting_start/end()`.
- Dependencies: vector state save/restore helpers, task thread flags, softirq/preempt control, optional `CONFIG_RISCV_ISA_V_PREEMPTIVE`.
- Integration role: equivalent of kernel-mode SIMD borrowing for RISC-V vector state, with extra machinery to survive preemption/traps.
- Risks: flags and nesting depth are subtle. Preemptive mode has separate kernel/user vector ownership transfer and dirty/restore bits; mismatched begin/end or wrong interrupt context would be dangerous.
- Study notes: if preemptive support is unavailable, code falls back to exclusive CPU-context ownership plus full task vector save.

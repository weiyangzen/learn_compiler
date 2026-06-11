# Research: sources/bpf-next/arch/riscv/include/asm/atomic.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/atomic.h`
Implements RISC-V atomic and atomic64 primitives using AMOs for simple ops and LR/SC loops for conditional ones like `fetch_add_unless`, with ordered/relaxed variants encoded through AQ/RL bits and fences. Dependencies are `cmpxchg.h` and generic atomic64 fallback rules; the main risk surface is memory-order correctness and the separate 32-bit vs 64-bit code generation paths.

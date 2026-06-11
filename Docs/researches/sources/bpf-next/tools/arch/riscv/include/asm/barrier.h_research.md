# Research: sources/bpf-next/tools/arch/riscv/include/asm/barrier.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/riscv/include/asm/barrier.h`
- Purpose: RISC-V memory and SMP barrier helpers built on the generic fence encoding macro layer.
- Important symbols and deps: `mb/rmb/wmb`, `smp_mb/rmb/wmb`, and acquire/release helpers using `RISCV_FENCE(...)`. Depends on [`asm/fence.h`](sources/bpf-next/tools/arch/riscv/include/asm/fence.h) and `linux/compiler.h`.
- Integration/risk/study notes: the file explicitly distinguishes device+memory ordering from memory-only ordering, which is the main thing to preserve when porting callers.

# Research: sources/bpf-next/arch/sparc/include/asm/smp_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/smp_32.h`
Purpose: sparc32 SMP declarations, xcall interfaces, and mailbox constants. It exposes boot CPU globals, `cpu_callin_map`, `sparc32_ipi_ops` with `cross_call/resched/single/mask_one`, helper `xc0..xc4`, CPU mapping, IPI send hooks, and PROM mailbox constants. Integration is with sun4m/sun4d SMP bring-up and cross-CPU function dispatch; risk is split between platform-specific backends and generic callers, with heavy dependence on PROM/mailbox conventions.

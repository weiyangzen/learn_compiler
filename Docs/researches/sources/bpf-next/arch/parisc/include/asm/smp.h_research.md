# Research: sources/bpf-next/arch/parisc/include/asm/smp.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/smp.h`
SMP declarations and constants: PDC rendezvous offsets, CPU-id mapping macros, IPI send hooks, and UP fallbacks. It integrates with AP boot and cross-CPU function calls; the raw CPU id source is `current_thread_info()->cpu`.

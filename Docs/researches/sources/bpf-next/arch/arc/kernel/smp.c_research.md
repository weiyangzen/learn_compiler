# Research: sources/bpf-next/arch/arc/kernel/smp.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/smp.c`
This file implements ARC generic SMP orchestration above platform hooks: CPU possible/present parsing from DT, secondary boot wait/kick, secondary CPU C entry, IPI message queuing, reschedule/call-function/stop delivery, and per-CPU IPI IRQ setup. `plat_smp_ops` is the extension point for hardware-specific SMP blocks like MCIP. Integration role is inter-CPU lifecycle and messaging. Risks: boot synchronization via `wake_flag`, cmpxchg-based IPI coalescing, and IRQ setup ordering are all subtle concurrency points.

# Research: sources/bpf-next/arch/sh/kernel/smp.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/smp.c`
- Purpose: SH SMP core: CPU maps, boot CPU and secondary CPU bring-up, hotplug disable/die/play-dead, IPI send/receive, stop-the-world helpers, and SMP-aware TLB shootdowns.
- Integration: heavily delegates to platform `mp_ops`; secondary startup depends on `stack_start` exported by `head_32.S`. Risk/study: this file owns most cross-CPU TLB semantics on MMU builds, so platform IPI correctness is critical.

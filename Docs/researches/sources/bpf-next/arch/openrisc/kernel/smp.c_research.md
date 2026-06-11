# Research: sources/bpf-next/arch/openrisc/kernel/smp.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/smp.c`
- Purpose: SMP boot, IPI dispatch, stop/reschedule callouts, and SMP-wide TLB/icache shootdowns.
- Important symbols: `secondary_release`, `secondary_thread_info`, `__cpu_up`, `secondary_start_kernel`, `handle_IPI`, `set_smp_cross_call`, `flush_tlb_*`.
- Dependencies/integration: coordinates with `head.S` secondary boot path, timer sync, `current_pgd`, generic CPU hotplug/startup code, and irqchip-provided cross-call callback.
- Risks/study notes: boot protocol is minimal and timing-sensitive. TLB flushes use synchronous IPIs. CPU bring-up fails hard if cross-call hook is unset.

# Research: sources/bpf-next/arch/mips/kernel/entry.S

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/entry.S`
- Purpose: common return-from-exception/IRQ/syscall assembly path and hazard barrier helper.
- Important symbols: `ret_from_exception`, `ret_from_irq`, `resume_userspace`, `work_pending`, `syscall_exit`, `restore_all`, `syscall_exit_partial`, `mips_ihb`.
- Dependencies/integration: tightly coupled to `thread_info` flags, `pt_regs` layout, scheduler entry points, signal/notify resume, tracing, and preemption config.
- Risks/study notes: this is core control-flow glue. Small flag/ordering mistakes here affect interrupt return, syscall exit work, and preemption safety across the whole architecture.

# Research: sources/bpf-next/arch/mips/kernel/sysrq.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/sysrq.c`
- Purpose: register a MIPS SysRq action to dump TLB state across CPUs.
- Important symbols: `sysrq_tlbdump_single()`, SMP workqueue wrapper `sysrq_tlbdump_othercpus()`, `sysrq_handle_tlbdump()`, `sysrq_tlbdump_op`, and init hook `mips_sysrq_init()`.
- Dependencies/integration: uses `dump_tlb_regs()`, `dump_tlb_all()`, `smp_call_function()`, `schedule_work()`, and `register_sysrq_key('x', ...)`.
- Risks: output serialization relies on `show_lock`; on SMP the initiating CPU dumps locally and schedules a work item to request dumps from others asynchronously, so output timing is not strictly atomic system-wide.
- Study notes: small but useful debug hook for TLB diagnostics.

# Research: sources/bpf-next/arch/loongarch/kernel/sysrq.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/sysrq.c`
- Registers a LoongArch-specific SysRq action to dump TLB state.
- `sysrq_handle_tlbdump()` runs `sysrq_tlbdump_single()` locally and, under `CONFIG_SMP`, schedules work that calls `smp_call_function()` to dump on other CPUs.
- A global `show_lock` serializes multi-CPU log output around `dump_tlb_regs()` and `dump_tlb_all()`.
- Integration is through `register_sysrq_key('x', &sysrq_tlbdump_op)` in `arch_initcall`.
- Risk: workqueue-based remote dumping is asynchronous relative to the local CPU’s output, so cross-CPU ordering is best-effort.

# Research: sources/bpf-next/arch/loongarch/kernel/smp.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/smp.c`
- Provides LoongArch SMP bring-up, IPI transport, CPU topology masks, hotplug hooks, and TLB shootdown helpers.
- Core globals are CPU logical/physical maps, `cpu_sibling_map`, `cpu_llc_shared_map`, `cpu_core_map`, `cpu_foreign_map`, plus per-CPU `cpu_state`; `calculate_cpu_foreign_map()` picks one representative sibling per core to reduce broadcast traffic.
- IPI plumbing is hardware-specific: `csr_mail_send()` uses mailbox IOCSR registers, `ipi_write_action()` sends IPI actions, `loongson_ipi_interrupt()` decodes `SMP_RESCHEDULE`, `SMP_CALL_FUNCTION`, `SMP_IRQ_WORK`, and `SMP_CLEAR_VECTOR`.
- Boot flow spans `loongson_smp_setup()`, `loongson_prepare_cpus()`, `loongson_boot_secondary()`, `start_secondary()`, and `__cpu_up()`; topology masks are finalized as secondaries come online.
- Risks/study notes: `cpu_starting` / `cpu_running` completions are global rather than per-CPU, so ordering assumptions matter; hotplug clears sibling/LLC state and spins in `idle_play_dead()` waiting for mailbox wakeup; TLB flush routines optimize the single-mm-user case by clearing remote `cpu_context()` state instead of broadcasting.

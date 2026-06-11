# Research: sources/bpf-next/arch/parisc/kernel/smp.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/smp.c`
- Purpose/integration: SMP IPI transport, secondary CPU boot/shutdown, per-CPU initialization, and hotplug coordination for PA-RISC.
- Key symbols/deps/risks/study notes: `ipi_interrupt()`, `ipi_send()`, `smp_callin()`, `smp_boot_one_cpu()`, `__cpu_up()`, `__cpu_disable()`, `arch_cpuhp_cleanup_dead_cpu()` depend on per-CPU `cpu_data`, PDC rendezvous, IRQ init, scheduler IPIs, and topology/hotplug helpers. Study the boot handshake through `cpu_now_booting` and PDC rendezvous; visible risks are fixed-time waits/sleeps during shutdown and the delicate interaction between pending IPI bits, locks, and interrupt state.

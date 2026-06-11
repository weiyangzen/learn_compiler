# Research: sources/bpf-next/arch/um/kernel/smp.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/smp.c`
Purpose: kernel-side SMP/IPI support for UML CPUs. Important symbols: IPI vector enum, `arch_smp_send_reschedule()`, `arch_send_call_function_*()`, `smp_send_stop()`, `uml_ipi_handler()`, `uml_start_secondary()`, `smp_prepare_cpus()`, `__cpu_up()`, `uml_ncpus_setup()`. Dependencies: host hooks `os_send_ipi()`, `os_start_cpu_thread()`, futex-based startup coordination, per-CPU idle tasks, timer setup, and CPU-hotplug helpers. Integration role: coordinates guest SMP semantics on top of host pthread-backed CPUs. Risks/study notes: stop IPI spins forever in `pause()`, so teardown depends on process death; startup handshakes rely on paired memory barriers and futex transitions, making ordering bugs plausible.

# Research: sources/bpf-next/arch/arm64/kernel/smp.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/smp.c`
Purpose: arm64 SMP bring-up, CPU hotplug, CPU enumeration, and IPI plumbing. Important symbols include `secondary_data`, `__cpu_up`, `secondary_start_kernel`, `cpu_die_early`, `smp_init_cpus`, `smp_prepare_cpus`, `set_smp_ipi_range_percpu`, and the IPI helpers/handlers (`ipi_setup`, `do_handle_IPI`, `smp_send_stop`); the file also tracks `cpus_stuck_in_kernel` and supports NMI-style IPIs when IRQ priority masking exists. Dependencies span `struct cpu_operations`, GICv3 IRQ APIs, ACPI MADT parsing, DT CPU discovery, NUMA/topology hooks, KVM/hyp mode checks, and generic hotplug/IRQ core code. Risks are mostly state-machine and platform-integration related: duplicate MPIDRs are fatal to sane topology, boot-failure reporting depends on early boot status values, per-CPU vs shared IPI descriptor modes must match IRQ allocation, and the stop/crash-stop path explicitly acknowledges races with CPUs coming online during panic handling.

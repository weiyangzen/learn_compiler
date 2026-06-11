# Research: sources/bpf-next/arch/csky/kernel/smp.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/smp.c`
Full SMP/IPI support. It defines IPI message types and per-CPU stats, handles reschedule/call-function/irq-work IPIs, wires platform-specific send-IPI callbacks, enumerates CPUs from DT, performs secondary CPU boot by seeding global handoff variables, and contains CPU hotplug teardown/re-entry logic. Integration spans boot, IRQ, scheduler, MMU, and CPUHP; main risks are the ad hoc global secondary-boot mailbox and busy waits on `cpu_online()`/`secondary_stack`.

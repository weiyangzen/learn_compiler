# Research: sources/bpf-next/arch/x86/include/asm/hardirq.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hardirq.h`
Defines per-CPU IRQ statistics structure `irq_cpustat_t`, softirq pending storage, and KVM mitigation helpers. It is central bookkeeping for interrupt/NMI/APIC/KVM vector accounting; config-gated layout means consumers must not assume fields exist across builds.

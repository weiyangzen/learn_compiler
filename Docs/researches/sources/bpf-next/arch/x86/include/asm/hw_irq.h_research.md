# Research: sources/bpf-next/arch/x86/include/asm/hw_irq.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hw_irq.h`
Declares x86 IRQ allocation metadata (`irq_alloc_info`, `irq_cfg`), vector lock helpers, error counters, vector tables, and related IRQ-domain plumbing. It ties APIC/IOAPIC/MSI allocation to per-vector dispatch; study the config-dependent hierarchy support and sentinel values like `VECTOR_UNUSED`/`VECTOR_SHUTDOWN`.

# Research: sources/bpf-next/arch/x86/include/asm/irqdomain.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/irqdomain.h`
Declares x86 IRQ-domain helpers and types for vector domains, IOAPIC domains, and default PCI MSI domains. It connects generic Linux irqdomain infrastructure to x86 APIC/IOAPIC/MSI allocation policy; study the separate domain types (`LEGACY`, `STRICT`, `DYNAMIC`) and default-domain creation paths.

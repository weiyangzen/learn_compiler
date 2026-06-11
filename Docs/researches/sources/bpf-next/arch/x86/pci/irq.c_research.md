# Research: sources/bpf-next/arch/x86/pci/irq.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/irq.c`
- Purpose: legacy x86 PCI INTx routing stack using `$PIR`/`$IRT` tables, chipset-specific routers, ELCR programming, and fallback assignment heuristics.
- Important symbols: routing table parsers `pirq_find_routing_table()` / `pirq_convert_irt_table()`, `struct irq_router` and many chipset `get`/`set` handlers, `pcibios_lookup_irq()`, `pcibios_fixup_irqs()`, and runtime hooks `pcibios_enable_irq` / `pcibios_disable_irq`.
- Dependencies/config: uses DMI quirks, raw PCI access, ACPI/noirq interaction, IO-APIC vs PIC routing, BIOS IRQ routing under `CONFIG_PCI_BIOS`, and many chipset-specific config-space or port-IO registers.
- Integration role: bridges firmware routing descriptions to actual Linux IRQ numbers, sharing one IRQ across all devices on the same PIRQ and programming router hardware where permitted.
- Risks/study notes: this is heavily legacy and heuristic-driven. The same device may be routed via direct PIRQ tables, bridge swizzling, BIOS callbacks, or IO-APIC MP-table lookup. When studying an IRQ anomaly, follow `pcibios_lookup_irq()` and note DMI overrides and `PCI_USE_PIRQ_MASK` behavior.

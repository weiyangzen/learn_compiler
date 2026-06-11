# Research: sources/bpf-next/arch/x86/include/asm/irq_remapping.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/irq_remapping.h`
Defines IRQ-remapping capabilities, posted-interrupt metadata for AMD/Intel, and the global IRQ-remap control API plus posted-MSI support helpers. It integrates vector domains, IOAPIC/MSI allocation, IOMMU interrupt remapping, and posted interrupt delivery; config stubs make behavior collapse to no-op/`-ENODEV` when unavailable.

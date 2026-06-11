# Research: sources/bpf-next/drivers/iommu/hyperv-iommu.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/hyperv-iommu.c`
Purpose: Hyper-V stub IOMMU/IRQ-remapping support for x86, mainly wrapping the emulated I/O APIC in an IRQ remapping domain. Important symbols are `hyperv_irq_remap_ops`, guest-vs-root partition split in `hyperv_prepare_irq_remapping()`, guest affinity restriction via `ioapic_max_cpumask`, and root-partition MSI composition through `hyperv_root_ir_compose_msi_msg()`. Dependencies are x86 IRQ-remapping infrastructure, Hyper-V helpers, APIC/IOAPIC code, and `CONFIG_IRQ_REMAP`; integration role is not DMA translation but interrupt remapping domain provisioning on Hyper-V. Risks/study notes: all logic is behind `CONFIG_IRQ_REMAP`, guest mode deliberately limits affinity to CPUs with 8-bit APIC IDs, and root mode maintains Hyper-V IOAPIC interrupt mappings in `chip_data`.

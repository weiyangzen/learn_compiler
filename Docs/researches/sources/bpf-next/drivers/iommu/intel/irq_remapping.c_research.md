# Research: sources/bpf-next/drivers/iommu/intel/irq_remapping.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/irq_remapping.c`
Purpose: Intel VT-d interrupt remapping core for IOAPIC, HPET, and MSI/MSI-X; owns IR table allocation, IRTE programming, enable/disable flows, irqdomain integration, posted-interrupt variants, and hotplug handling.

Important symbols/configuration: `struct irq_2_iommu`, `struct intel_ir_data`, global `eim_mode`, `irq_2_ir_lock`, `alloc_irte()`, `modify_irte()`, `clear_entries()`, `intel_setup_irq_remapping()`, `intel_enable_irq_remapping()`, `intel_irq_remapping_alloc/free/activate/deactivate()`, `intel_ir_chip` vs `intel_ir_chip_post_msi`, and `intel_irq_remap_ops`. Source-ID verification is encoded through `SVT_*`/`SQ_*` and helpers like `set_msi_sid()`.

Dependencies/integration/risks/study notes: Heavily coupled to DMAR ACPI parsing, queued invalidation (`qi_*`), irqdomain/MSI parent domain APIs, xAPIC/x2APIC state, and posted interrupt support. Concurrency is delicate: IRTE updates rely on lock ordering plus 128-bit atomic replace for posted formats. Risks include firmware scope mismatches disabling IR, kdump/pre-enabled table handoff complexity, and correctness of source-ID checks/flush ordering after any IRTE mutation.

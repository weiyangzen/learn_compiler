# Research: sources/bpf-next/include/linux/dmar.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dmar.h`
Intel DMAR/IOMMU interface header covering ACPI DMAR table parsing, DRHD unit bookkeeping, hotplug helpers, IRQ remapping, and IRTE layout. Key pieces are `struct dmar_drhd_unit`, dev-scope iteration macros, config-gated parser/hotplug entry points, and `struct irte` with overlapping bitfield views for remapped vs posted interrupt modes. Dependencies include ACPI, MSI, IRQ, RCU/list/rwsem infrastructure; integration role is cross-subsystem glue between x86 firmware discovery, Intel IOMMU setup, and interrupt remapping. Risks/study notes: heavy `CONFIG_*` gating changes API availability, iteration macros depend on correct RCU/lock context (`dmar_rcu_check()`), and the `struct irte` bitfield ABI is architecture/compiler-sensitive.

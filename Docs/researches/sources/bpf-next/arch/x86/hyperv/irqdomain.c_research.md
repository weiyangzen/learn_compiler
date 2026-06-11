# Research: sources/bpf-next/arch/x86/hyperv/irqdomain.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/irqdomain.c`
- Purpose: Hyper-V root-partition IRQ domain/MSI mapping support using hypercalls to map PCI and IOAPIC interrupts.
- Important symbols/config: `hv_map_interrupt()`, `hv_unmap_interrupt()`, PCI helpers `hv_build_pci_dev_id()`, `hv_map_msi_interrupt()`, `hv_irq_compose_msi_msg()`, MSI-domain ops/chip, `hv_create_pci_msi_domain()`, `hv_map_ioapic_interrupt()`.
- Dependencies/integration: depends on per-CPU hypercall buffers, `cpumask_to_vpset()`, PCI MSI infrastructure, x86 vector domain, and Hyper-V device interrupt descriptors.
- Risks/study notes: retargeting is implemented by unmap/remap rather than dedicated retarget hypercalls because Hyper-V restricts changes. PCI-X bridges require extra bus-range shadow data when constructing device IDs.

# Research: sources/bpf-next/include/linux/msi.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/msi.h`
- Main internal MSI/MSI-X framework header for interrupt core, PCI MSI core, MSI domains, and low-level users. It defines MSI message format, descriptors, per-device MSI domain state, iteration APIs, PCI-specific MSI metadata, and generic MSI-domain infrastructure.
- Important symbols/config: `struct msi_msg`, `struct msi_desc`, `struct pci_msi_desc`, `msi_for_each_desc`, `msi_msg_set_addr()`, descriptor insertion/free APIs, generic domain types (`struct msi_domain_ops`, `struct msi_domain_info`, `struct msi_parent_ops`), plus many `CONFIG_GENERIC_MSI_IRQ` / `CONFIG_PCI_MSI` branches.
- Integration role: this is the internal object model connecting devices, irqdomains, MSI table indices, cached messages, PCI/MSI-X quirks, IOMMU MSI remapping, sysfs, and parent interrupt controllers.
- Risks/study notes: descriptor lifetime and locking are central; comments explicitly warn regular drivers away from storing `msi_desc *`. The API surface is highly config-sensitive and mixes software indices, hardware table slots, and domain-local cookies.

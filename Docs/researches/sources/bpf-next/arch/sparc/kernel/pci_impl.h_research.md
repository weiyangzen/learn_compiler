# Research: sources/bpf-next/arch/sparc/kernel/pci_impl.h

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_impl.h`
- Purpose: central internal header for SPARC PCI host-bridge drivers, defining PBM state and shared interfaces.
- Important symbols: `struct pci_pbm_info` aggregates controller/PBM register bases, OF metadata, resource windows, config-space characteristics, IOMMU/STC state, PCI bus numbers, and optional MSI state; `struct sparc64_msiq_ops` defines the controller-specific MSI queue contract.
- Dependencies/config: includes core Linux PCI/MSI types plus SPARC `prom`, `io`, and `iommu` headers; MSI members are gated by `CONFIG_PCI_MSI`.
- Integration role: this is the shared ABI between `pci_common.c`, controller drivers, and `pci_msi.c`; exported globals `pci_pbm_root` and `pci_num_pbms` let probes form the discovered PBM list.
- Risks: one structure carries many chipset-specific responsibilities, so fields are valid only for some controllers; callers must know whether config-space width is 8 vs 12 bits and whether IOMMU/STC/MSI facilities exist.
- Study notes: `config_space_reg_bits` is the key knob separating PCI vs PCIe config encoding; MSI setup/teardown callbacks are stored per PBM rather than globally.

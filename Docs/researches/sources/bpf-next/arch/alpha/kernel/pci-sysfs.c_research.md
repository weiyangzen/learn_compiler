# Research: sources/bpf-next/arch/alpha/kernel/pci-sysfs.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/pci-sysfs.c`
Purpose: Alpha-specific sysfs mmap support for PCI BARs and legacy PCI I/O/memory resources, including sparse-vs-dense address-space handling.
Important symbols: `hose_mmap_page_range`, `pci_mmap_resource`, `pci_create_resource_files`, `pci_mmap_legacy_page_range`, `pci_adjust_legacy_attr`, `pci_legacy_read`, `pci_legacy_write`.
Dependencies/integration: depends on `struct pci_controller` hose fields (`sparse_*_base`, `dense_*_base`) and generic PCI sysfs/resource infrastructure.
Risks/study notes: sparse mappings scale apparent size/addressing by `<< 5`; `pci_legacy_write` visibly calls `outb/outw/outl(port, val)` even though the local `out*` wrappers take `(value, port)`, which is a source-visible correctness risk.

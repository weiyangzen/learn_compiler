# Research: sources/bpf-next/arch/arm/mach-mv78xx0/pcie.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/pcie.c`
- PCIe host-controller support for up to eight ports. It discovers link-up ports, partitions the global PCIe memory and I/O apertures, programs MBUS windows, provides config-space read/write ops, fixes root-complex class codes, maps IRQs, and launches generic PCI probing through `pci_common_init()`.
- Dependencies: Orion PCIe helpers, MBUS window programming, legacy ARM PCI host plumbing. Risks/study notes: aperture sizing depends on `num_pcie_ports` through a fixed table; invalid counts panic; per-port config access is spinlock-protected; root bus can only host devices 0/1 locally.

# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_rdwr.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_rdwr.c`
- Purpose: generic MMIO/I/O-port/VGA access engine plus ioeventfd registration for BAR writes.
- Important symbols: endian-selecting `vfio_ioread*`/`vfio_iowrite*` macros; exported helpers `vfio_pci_core_ioread*`, `vfio_pci_core_iowrite*`, `vfio_pci_core_do_io_rw()`, `vfio_pci_core_setup_barmap()`, `vfio_pci_bar_rw()`, `vfio_pci_vga_rw()`, `vfio_pci_ioeventfd()`.
- Access model: all reads/writes are chunked to the widest aligned width allowed; excluded subranges are synthesized as read `0xFF` / dropped writes, used for MSI-X tables and ROM padding.
- BAR integration: `vfio_pci_bar_rw()` handles normal BARs and ROM specially, respects memory-enable gating for MMIO, avoids qword ROM access, and masks off MSI-X table space from direct userspace access.
- VGA/ioeventfd integration: VGA path maps legacy apertures via `ioremap`/`ioport_map` and arbitrates with VGA core; ioeventfds attach eventfd-triggered posted writes to BAR offsets, bounded by `VFIO_PCI_IOEVENTFD_MAX`.
- Risks/study notes: memory-enabled checks are lock-protected and must stay consistent with config-space emulation; ioeventfd explicitly forbids writes into MSI-X tables and 8-byte events, so any consumer assuming full BAR coverage will be surprised.

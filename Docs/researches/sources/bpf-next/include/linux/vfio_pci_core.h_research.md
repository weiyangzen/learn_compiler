# Research: sources/bpf-next/include/linux/vfio_pci_core.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vfio_pci_core.h`
Purpose: shared core declarations for VFIO PCI devices. Important symbols: offset/index macros for region addressing, `vfio_pci_core_device`, region abstraction (`vfio_pci_region`, `vfio_pci_regops`), DMA-buf helpers, read/write/MMAP/ioctl/reset/enable routines, I/O width helpers. Dependencies: PCI, VFIO core, IRQ bypass, UUID, notifier, optional P2PDMA/DMA-BUF. Integration role: reusable implementation substrate for vendor VFIO PCI drivers. Risks: device struct is large and stateful (MSI/X, ioeventfds, PM restore, SR-IOV tokening, dmabufs); BAR/config region access must honor alignment, memory enablement, and register-region capabilities. Study notes: `VFIO_PCI_OFFSET_SHIFT` partitions file offsets into region index + region offset; region ops allow vendor-specific extension regions on top of standard PCI regions.

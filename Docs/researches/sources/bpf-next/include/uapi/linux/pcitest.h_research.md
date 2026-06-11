# Research: sources/bpf-next/include/uapi/linux/pcitest.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/pcitest.h`
Purpose: ioctl ABI for the PCI endpoint test driver. It defines operation codes for BAR discovery, IRQ mode tests, DMA-like copy/read/write tests, doorbells, and IRQ clearing, plus IRQ type enums and `struct pci_endpoint_test_xfer_param`. Risks/study: transfer sizing uses `unsigned long`, so cross-arch tooling should watch width assumptions, and test semantics are driver-specific even though the ioctl numbers are stable.

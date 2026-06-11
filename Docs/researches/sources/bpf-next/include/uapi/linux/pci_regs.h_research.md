# Research: sources/bpf-next/include/uapi/linux/pci_regs.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/pci_regs.h`
Purpose: exhaustive macro database for PCI/PCI-X/PCIe configuration space, capabilities, extended capabilities, and newer protocol overlays including DOE, IDE, and CXL DVSECs. The file’s important content is the offset/mask namespace (`PCI_*`, `PCI_EXP_*`, `PCI_EXT_CAP_*`, `PCI_DVSEC_*`, etc.), which other headers and tools consume to parse raw config space. Risks/study: this is pure ABI/spec encoding with no runtime checks, so mistakes are usually bitmask/offset/endian bugs; version-specific comments matter because some registers only exist for certain capability versions or device types.

# Research: sources/bpf-next/drivers/char/xillybus/Kconfig

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/Kconfig`
- Purpose: Kconfig surface for Xillybus/XillyUSB transports and their shared class helper.
- Important symbols/config: `XILLYBUS` depends on `PCI || OF` and selects `CRC32` plus `XILLYBUS_CLASS`; transport options are `XILLYBUS_PCIE`, `XILLYBUS_OF`, and standalone `XILLYUSB`.
- Dependencies/integration: exposes which transports are compiled and shows that USB support is independent from `XILLYBUS`.
- Risks/study notes: transport prerequisites differ materially: PCIe needs `PCI_MSI`, OF needs `OF && HAS_DMA && HAS_IOMEM`, USB only needs `USB`.

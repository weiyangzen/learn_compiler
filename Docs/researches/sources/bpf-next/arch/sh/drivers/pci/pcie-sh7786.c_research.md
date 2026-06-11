# Research: sources/bpf-next/arch/sh/drivers/pci/pcie-sh7786.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/pcie-sh7786.c`
Purpose: multi-port SH7786 PCIe host-controller bring-up including clocks, PHY programming, address windows, async per-port init, and DMA offset fixups. Key symbols: `sh7786_pcie_port`, resource tables, `sh7786_pci_channels`, `phy_write_reg()`, `pcie_clk_init()`, `phy_init()`, `pcie_init()`, `pcibios_bus_add_device()`, `sh7786_pcie_init()`. Dependencies/integration: uses SH clocks, async init, mode pins, PCIe register header, and generic PCI controller registration. Risks/study notes: many hard-coded PHY magic values and timeout polls; ports are initialized asynchronously but synchronized before registration to preserve ordering; some resource windows are disabled dynamically based on `MMSELR` and 29-bit mode.

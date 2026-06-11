# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-fu740.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-fu740.c`
SiFive FU740 RC glue driver that manages a separate management register block, PERST/power GPIOs, AUX clock, reset sequencing, PHY register programming through CR-parameter sideband interfaces, and a two-stage link-speed bring-up workaround. Important symbols are `fu740_pcie_init_phy()`, `fu740_phyregwrite()`, `fu740_pcie_host_init()`, and `fu740_pcie_start_link()` which temporarily forces 2.5 GT/s then restores the original target speed. Integration role is host-only DWC setup with heavy board/PHY sequencing; risks are opaque magic PHY writes, fragile polling-based handshake on PHY ack bits, and the speed-forcing workaround that assumes soft reset cleared prior firmware state.

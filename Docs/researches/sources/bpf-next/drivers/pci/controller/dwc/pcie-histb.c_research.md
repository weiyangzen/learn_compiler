# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-histb.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-histb.c`
HiSilicon STB RC glue driver using sideband-controlled DBI read/write windows, custom link-up detection, explicit clock/reset/regulator management, and optional PHY control. Key symbols are `histb_pcie_read_dbi()/write_dbi()`, `histb_pcie_host_enable()/disable()`, custom `histb_pci_ops`, and `histb_pcie_host_init()` which switches controller mode to RC. It integrates by overriding DBI access paths rather than using plain MMIO; risks include sideband DBI mode toggling around every access, permissive PHY handling when absent, and incomplete error unwinding in the clock/reset enable sequence.

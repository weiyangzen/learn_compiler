# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-plat.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-plat.c`
A minimal platform driver that instantiates the generic DWC block either as RC (`snps,dw-pcie`) or EP (`snps,dw-pcie-ep`) with almost no silicon-specific behavior. Important pieces are `dw_plat_pcie_probe()`, empty `dw_plat_pcie_host_ops`, simple EP IRQ dispatch in `dw_plat_pcie_ep_raise_irq()`, and fixed EPC features enabling MSI/MSI-X. Its integration role is a generic fallback/bring-up wrapper around `dw_pcie_host_init()` and `dw_pcie_ep_init*()`; study it as the smallest example of how little a glue driver needs, but note it assumes the common code can discover all hardware resources and quirks.

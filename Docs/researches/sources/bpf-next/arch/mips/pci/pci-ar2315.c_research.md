# Research: sources/bpf-next/arch/mips/pci/pci-ar2315.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-ar2315.c`
- Purpose: AR2315/AR2316 PCI host driver with config-space switching, DMA address translation, and IRQ-domain setup.
- Key symbols/config: `ar2315_pci_ctrl` owns MMR/config mappings, chained IRQ, `irq_domain`, and controller resources. `ar2315_pci_cfg_access()` toggles `AR2315_PCIMISC_CFG_SEL` to switch memory vs config cycles. DMA translation is customized by `phys_to_dma()`/`dma_to_phys()` using `AR2315_PCI_HOST_SDRAM_BASEADDR`.
- Dependencies/integration: platform driver `"ar2315-pci"` registers a `pci_controller`, initializes a local IRQ domain for `AR2315_PCI_IRQ_*`, and programs the host controller’s own BARs/command register.
- Risks/study notes: only one external device IRQ is surfaced (`slot ? 0 : apc->irq_ext`), matching the documented single-device topology. Config access and normal memory access share the same external window, so mode switching matters.

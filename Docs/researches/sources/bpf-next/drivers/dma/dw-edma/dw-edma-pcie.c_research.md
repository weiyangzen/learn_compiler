# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-pcie.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-pcie.c`
- PCIe glue driver that discovers register/LL/data BAR mappings, MSI vectors, channel counts, and map format from hardcoded defaults plus vendor-specific extended capabilities, then instantiates the generic eDMA core.
- Key symbols are the preset layout tables (`snps_edda_data`, `xilinx_mdb_data`), VSEC parsers for Synopsys/Xilinx, BAR-to-region population, platform ops (`irq_vector`, `pci_address`), and `dw_edma_pcie_probe/remove`.
- Dependencies: PCI core, `linux/dma/edma.h` types, the generic `dw_edma_probe/remove` exported by `dw-edma-core.c`, and vendor/device ID matching.
- Integration role: converts PCI-discovered resources into a populated `struct dw_edma_chip` with LL/data regions for each channel, including special HDMA non-LL fallback when Xilinx device-memory offset is unavailable.
- Risks/study notes: this file is heavily hardware-layout dependent; VSEC parsing or BAR-offset mistakes produce valid-looking probes with unusable DMA, and the Xilinx path has a major mode switch (`non_ll`) that changes downstream core behavior.

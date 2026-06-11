# Research: sources/bpf-next/drivers/dma/dw-axi-dmac/dw-axi-dmac.h

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-axi-dmac/dw-axi-dmac.h`
- Private ABI/header for the AXI DMAC driver: defines hardware limits, driver-private structs, register offsets, bit fields, interrupt enums, and small casting helpers used by the platform file.
- Core data structures are `dw_axi_dma_hcfg`, `axi_dma_chan`, `dw_axi_dma`, `axi_dma_chip`, the packed on-wire `axi_dma_lli`, and software descriptor wrappers `axi_dma_hw_desc` / `axi_dma_desc`.
- Integration detail: this header is the contract between probe/transfer code and the hardware layout, especially for register programming (`DMAC_CHEN`, `CH_CTL_*`, `CH_CFG*`) and endian-safe LLI formatting.
- Risk: almost every numeric encoding is here; wrong interpretation of width/burst/interrupt constants would silently corrupt transfers, and the packed LLI layout is binary-tooling-relevant because hardware DMA fetches it directly.

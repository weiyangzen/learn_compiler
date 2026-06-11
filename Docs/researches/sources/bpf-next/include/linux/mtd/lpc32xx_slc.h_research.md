# Research: sources/bpf-next/include/linux/mtd/lpc32xx_slc.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/lpc32xx_slc.h`
- Purpose: same as the MLC header, but for the LPC32xx SLC NAND controller.
- Key symbols: `struct lpc32xx_slc_platform_data` with a `dma_filter_fn`.
- Dependencies/integration: board files/DT glue pass DMA selection logic into the SLC controller driver. Risk/study notes: nearly identical to the MLC variant, so mismatching the two platform data types would be an easy integration mistake.

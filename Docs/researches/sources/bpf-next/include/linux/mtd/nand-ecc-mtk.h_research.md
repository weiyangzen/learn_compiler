# Research: sources/bpf-next/include/linux/mtd/nand-ecc-mtk.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand-ecc-mtk.h`
- Purpose: API for the Mediatek ECC engine used by NAND controllers.
- Key symbols: `enum mtk_ecc_mode`, `enum mtk_ecc_operation`, `struct mtk_ecc_stats`, `struct mtk_ecc_config`, encode/enable/wait/stats APIs, DT acquisition via `of_mtk_ecc_get()`.
- Dependencies/integration: host NAND controllers call into this standalone ECC engine for DMA/NFI-based encode/decode. Risk/study notes: config includes DMA address, strength, sectors, and length, so caller-side setup must match controller DMA layout exactly.

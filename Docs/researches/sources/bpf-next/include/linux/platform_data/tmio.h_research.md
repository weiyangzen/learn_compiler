# Research: sources/bpf-next/include/linux/platform_data/tmio.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/tmio.h`
Purpose: TMIO MMC platform flags/data. Key symbols: numerous `TMIO_MMC_*` capability flags and `struct tmio_mmc_data` with DMA-private pointers, clock, capabilities, OCR mask, DMA offset, max block/segs. Integration role is parameterizing variant-specific TMIO/MMC host behavior. Risks/study: flags encode subtle controller-generation differences; reading driver consumers is necessary to know which are mandatory vs opportunistic.

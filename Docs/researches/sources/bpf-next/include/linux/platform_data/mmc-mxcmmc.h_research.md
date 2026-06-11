# Research: sources/bpf-next/include/linux/platform_data/mmc-mxcmmc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmc-mxcmmc.h`
Purpose: i.MX MMC/SD slot board hooks. Key symbols: `struct imxmmc_platform_data` with RO callback, init/exit detection hooks, OCR mask, `setpower`, and `dat3_card_detect`. Depends on IRQ and MMC headers. Integration role is giving the host driver slot electrical capabilities and a card-detect interrupt plumbing path. Risks/study: callback return conventions are documented in comments and need exact adherence.

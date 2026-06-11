# Research: sources/bpf-next/include/linux/platform_data/pxa_sdhci.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/pxa_sdhci.h`
Purpose: PXA SDHCI platform-data header. Key symbols: `PXA_FLAG_*`, `struct sdhci_pxa_platdata` with delay tuning, max speed, caps, quirks, and PM caps. Integration role is encoding PXA/MMP clock-delay and slot wiring requirements for the SDHCI driver. Risks/study: `clk_delay_*` semantics differ across SoCs, explicitly called out in comments.

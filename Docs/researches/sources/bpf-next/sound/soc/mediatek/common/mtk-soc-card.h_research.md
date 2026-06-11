# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-soc-card.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-soc-card.h`
Purpose: shared per-card private-data definition for MediaTek machine drivers.

Important symbols/configuration: `struct mtk_soc_card_data` holds `sof_priv`, the saved SOF fixup list, platform card data, optional accdet component, and opaque machine-private data.

Dependencies/integration: used by `mtk-dsp-sof-common.c` and `mtk-soundcard-driver.c`.

Risks/study notes: this is a small but central handshake structure between generic card-probe logic and SoC/machine-specific extensions.

# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-dai-adda-common.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dai-adda-common.h`
Purpose: public enums and prototypes for ADDA rate conversion helpers.

Important symbols/configuration: `enum adda_input_mode_rate`, `enum adda_voice_mode_rate`, `enum adda_rxif_delay_data`, and the two helper declarations.

Dependencies/integration: consumed by SoC-specific MediaTek analog front-end code.

Risks/study notes: the enums encode hardware register values, not raw Hertz, so they are part of the common translation contract.

# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-dsp-sof-common.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dsp-sof-common.c`
Purpose: MediaTek sound-card glue for coexistence with SOF topologies, especially BE fixup routing and late DAPM route creation.

Important symbols/configuration: exported `mtk_sof_dai_link_fixup()`, `mtk_sof_card_probe()`, `mtk_sof_card_late_probe()`, and `mtk_sof_dailink_parse_of()`. Internal helpers `mtk_sof_find_tplg_be()` and `mtk_sof_check_tplg_be_dai_link_fixup()` locate the active SOF backend associated with a normal backend so that topology-driven `be_hw_params_fixup` can be reused.

Dependencies/integration: uses `struct mtk_soc_card_data` and `struct mtk_sof_priv` from headers here, DPCM FE/BE walking, DAPM route insertion, and existing `be_hw_params_fixup` callbacks from normal links or SOF component drivers. It is wired by `mtk_soundcard_common_probe()` when an ADSP phandle is present.

Risks/study notes: it overwrites `be_hw_params_fixup` on all no-PCM links and preserves originals in a side list, so ordering and lifetime matter. DAPM route patching is dynamic and based on CPU DAI widgets discovered at runtime. OF parsing can replace the card’s link table with a filtered subset, which changes later link iteration behavior.

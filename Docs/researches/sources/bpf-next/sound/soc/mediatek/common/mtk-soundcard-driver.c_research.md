# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-soundcard-driver.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-soundcard-driver.c`
Purpose: generic MediaTek sound-card probe/parsing helper, handling DT link parsing, optional codec dummies, clock-provider format parsing, optional SOF/ADSP integration, accessory-detect lookup, and common startup constraints.

Important symbols/configuration: `parse_dai_link_info()` plus helpers `set_card_codec_info()` and `set_dailink_daifmt()` populate card links from DT subnodes. `mtk_soundcard_startup()` applies per-direction rate/channel constraints from platform card data; `mtk_soundcard_common_probe()` is the main orchestrator that sets card name, routing, platform nodes, optional ADSP/SOF behavior, optional legacy probe path, and finally registers the card.

Dependencies/integration: depends on `mtk-dsp-sof-common.h`, `mtk-soc-card.h`, and an external `mtk_soundcard_pdata`/`mtk_platform_card_data` contract from headers not shown here. It is the high-level common machine-driver layer above the AFE/DAI helpers.

Risks/study notes: it conditionally mutates `card->dai_link` and `card->name`, then restores links on failure; that makes probe order and cleanup important. If no `audio-routing` exists it falls back to a legacy machine-specific callback, so the file supports two configuration models. The generic parser sets dummy codecs when no codec child is present, enabling dynamic or DSP-routed links.

# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-common.h

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-common.h`
- Purpose: Shared MT8183 audio definitions: memif IDs, DAI IDs, IRQ IDs, protocol enums, MCK IDs, and the per-device private state layout.
- Important symbols/configuration: `struct mt8183_afe_private` holds clock handles, DAI-private pointers, MTKAIF calibration/protocol fields, and cached MCK rates. Enum ordering is used heavily by memif/DAI/IRQ tables in other files.
- Dependencies: Includes `mtk-base-afe.h` and Linux/ASoC core headers; shared across every MT8183 audio compilation unit.
- Integration role: This is the central contract tying together the platform driver, DAI blocks, and machine drivers.
- Risks: Because `dai_priv[]` is a typeless `void *` array indexed by DAI IDs, mismatched casting or enum drift would be hard to catch at compile time.
- Study notes: `MT8183_DAI_ADDA` starts immediately after `MT8183_MEMIF_NUM`, so memif IDs and DAI IDs intentionally share one numeric space.

# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-common.h

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-common.h`
- Purpose: shared MT8188 AFE driver definitions spanning DAI IDs, IRQ IDs, top-clock-gate IDs, per-device private state, and helper declarations.
- Important symbols: the first enum lays out the driver-local DAI/memif/IO index space; `MT8188_TOP_CG_*` is used by the clock code; `MT8188_AFE_IRQ_*` indexes `afe->irqs`; `struct mt8188_afe_private` stores clock arrays, regmap handles, IRQ timing state, MTKAIF calibration state, and one `dai_priv[]` slot per DAI.
- Dependencies: ALSA SoC core, regmap, linked-list support, and the shared MediaTek AFE base layer (`../common/mtk-base-afe.h`).
- Integration role: this is the central glue header for the whole MT8188 audio driver subset; nearly every `.c` file relies on its enums and `afe_priv` layout.
- Risks: `dai_priv[]` is a typeless `void *` registry shared across unrelated DAIs, so correctness depends entirely on each caller using the right index and cast.
- Study notes: `MT8188_SOC_ENUM_EXT` wraps `snd_kcontrol_new` construction and is used heavily in the PCM/memif control definitions.

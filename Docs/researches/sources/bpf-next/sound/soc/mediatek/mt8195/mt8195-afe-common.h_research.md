# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-common.h

Source group: `group-004372-ad1a75189b04`
Grouped report: `Docs/researches/groups/group-004372-ad1a75189b04_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-common.h`
- Purpose: central MT8195 audio-private definitions shared across the AFE platform code and DAI drivers.
- Important symbols/config: contiguous DAI/memif/io enums (`MT8195_AFE_MEMIF_*`, `MT8195_AFE_IO_*`), top clock-gate IDs, IRQ IDs, ETDM enable bit positions, MTKAIF MISO lane count, `struct mtkaif_param`, and `struct mt8195_afe_private`.
- Dependencies: ALSA SoC types, regmap, Linux list support, and MediaTek base AFE infrastructure from `../common/mtk-base-afe.h`.
- Integration role: defines the indexing model for per-DAI private storage, per-IRQ timing metadata, topckgen access, runtime clock arrays, and MTKAIF calibration state that other MT8195 units will fill and consume.
- Risks: many arrays depend on enum contiguity and exact `*_NUM` math; any reordering breaks private indexing silently. `afe_on_ref_cnt` and `top_cg_ref_cnt[]` indicate shared-resource accounting, but the shown clock code does not use them directly, so ownership likely spans multiple files.
- Study notes: treat this header as the SoC-private schema. The `MT8195_SOC_ENUM_EXT` macro is a convenience wrapper for mixer controls that stores a device ID plus enum metadata in `private_value`.

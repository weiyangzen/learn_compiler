# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-reg.h

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-reg.h`
- Purpose: Central MT8365 audio register map and bitfield definitions used by the MT8365 AFE/DAI drivers.
- Important symbols/configuration: Large address block for AFE/I2S/PCM/ASRC/DMIC/TDM/SPDIF registers; bit macros such as `AFE_I2S_CON_*`, `PCM_INTF_CON1_*`, `DMIC_TOP_CON_*`, `AFE_ASRC_2CH_*`; `MAX_REGISTER` caps regmap range.
- Dependencies/integration: Included by MT8365 driver code to keep MMIO access symbolic and shared across subdrivers.
- Risks/study notes: This file is ABI-critical for register programming; any bad offset/bit definition silently breaks hardware. A few macros encode values directly with `FIELD_PREP`, so callers must avoid double-prepping.

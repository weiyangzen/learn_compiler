# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-dai-adda-common.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dai-adda-common.c`
Purpose: small helper file translating sample rates into MediaTek ADDA DL/UL hardware enum values.

Important symbols/configuration: exported `mtk_adda_dl_rate_transform()` and `mtk_adda_ul_rate_transform()`.

Dependencies/integration: depends on `struct mtk_base_afe` only for logging; used by SoC-specific ADDA DAIs elsewhere.

Risks/study notes: unsupported rates silently fall back to 48 kHz enum values after logging, so callers do not get hard validation here.

# Research: sources/bpf-next/sound/soc/mediatek/common/Makefile

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/Makefile`
Purpose: Kbuild rules for shared MediaTek audio infrastructure.

Important symbols/configuration: `snd-soc-mtk-common-y := mtk-afe-platform-driver.o mtk-afe-fe-dai.o mtk-dsp-sof-common.o mtk-soundcard-driver.o` plus `mtk-dai-adda-common.o`; `mtk-btcvsd.o` is separate under `CONFIG_SND_SOC_MTK_BTCVSD`.

Dependencies/integration: defines the shared library-like object linked by SoC-specific MediaTek audio drivers.

Risks/study notes: the common object bundles both low-level FE/memif helpers and higher-level sound-card/SOF glue, so consumers get a broad API surface from one config.

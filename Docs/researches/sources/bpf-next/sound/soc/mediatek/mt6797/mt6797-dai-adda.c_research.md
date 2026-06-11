# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-dai-adda.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-dai-adda.c`
Defines the MT6797 ADDA DAI, its DAPM graph, and `hw_params` programming for playback/capture signal paths. Key logic is in `mtk_dai_adda_hw_params()`, which programs playback SRC/gain registers and capture `NEWIF`/UL source settings based on sample rate, using helper transforms from `../common/mtk-dai-adda-common.h`; `mtk_adda_ul_event()` inserts a 125–135 µs delay on capture power-down. Dependencies are the interconnection indices, `mt6797-reg.h` bitfields, and base AFE registration list. Risk/study note: this file contains a lot of magic register constants (`0xf74f0000`, `0x7ba70000`, `0x03F87201`); any retune requires hardware documentation because these are not self-describing.

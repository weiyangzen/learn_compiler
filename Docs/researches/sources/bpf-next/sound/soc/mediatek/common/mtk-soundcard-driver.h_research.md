# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-soundcard-driver.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-soundcard-driver.h`
Shared MediaTek soundcard interface header for machine/platform drivers. Key types are `enum mtk_pcm_constraint_type`, `struct mtk_pcm_constraints_data`, `struct mtk_platform_card_data`, and `struct mtk_soundcard_pdata`, which bundle jack metadata, PCM constraint tables, SOF-private data, and a `soc_probe` callback. It depends on ALSA SoC core types (`snd_soc_card`, `snd_soc_jack`, `snd_soc_ops`, `snd_pcm_substream`) and acts as the contract between generic soundcard startup/probe helpers and board-specific code. Risk/study note: this file is purely declarative, so correctness hinges on external code matching enum ordering, jack counts, and constraint array sizes.

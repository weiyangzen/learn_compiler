# Research: sources/bpf-next/sound/soc/amd/acp-rt5645.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp-rt5645.c`
Purpose: simple AMD Carrizo machine driver for Realtek RT5645 playback/capture over ACP DMA.

- Important symbols: `cz_aif1_hw_params()` sets codec PLL/sysclk from `CZ_PLAT_CLK` and stream rate, `cz_init()` installs jack detection, `cz_dai_rt5650[]` defines separate playback/capture links, and `cz_probe()` registers the card.
- Dependencies: ACPI match `"AMDI1002"`, RT5645 codec support, DesignWare I2S CPU DAIs, and platform `"acp_audio_dma.0"`.
- Integration role: exposes widgets/routes for headphones/speakers/mics and leaves DMA/routing execution to the ACP DMA platform.
- Risks: no explicit channel/rate constraints are imposed here, so behavior relies on lower layers and codec support; card state is static-global style.
- Study notes: this is the smallest AMD machine driver in the subset and is a good baseline before reading the more complex DA7219/RT5682 machine file.

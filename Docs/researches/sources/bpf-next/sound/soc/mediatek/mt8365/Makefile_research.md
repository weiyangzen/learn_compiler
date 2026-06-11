# Research: sources/bpf-next/sound/soc/mediatek/mt8365/Makefile

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/Makefile`
- Purpose: Kbuild manifest for the MT8365 Mediatek sound driver subset.
- Important symbols/configuration: `snd-soc-mt8365-pcm-y` aggregates the platform driver objects `mt8365-afe-clk.o`, `mt8365-afe-pcm.o`, and DAI implementations for ADDA, DMIC, I2S, and PCM. `obj-$(CONFIG_SND_SOC_MT8365)` builds the platform driver, while `obj-$(CONFIG_SND_SOC_MT8365_MT6357)` adds the board/machine driver `mt8365-mt6357.o`.
- Dependencies: entirely driven by Kconfig symbols; object ordering also reflects internal layering, with clock/platform core first and per-DAI files layered on top.
- Integration role: this is the compilation boundary for the MT8365 AFE support. It shows that the platform code is modularized into clock control, PCM core, and individual DAI blocks.
- Risks: if a new DAI source file is added and not listed here, the registration callback table in C may reference functions that never link. The machine driver is separately gated, so a platform-only build may exist without a usable board integration.
- Study notes: this file is the quickest map of subsystem composition; it confirms which code files belong to subset A and which feature blocks exist even before reading the C sources.

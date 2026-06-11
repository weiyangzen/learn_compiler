# Research: sources/bpf-next/sound/soc/mediatek/mt8195/Makefile

Source group: `group-004372-ad1a75189b04`
Grouped report: `Docs/researches/groups/group-004372-ad1a75189b04_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/Makefile`
- Purpose: Kbuild wiring for MT8195 audio support.
- Important symbols/config: `snd-soc-mt8195-afe-y` aggregates the platform driver objects; `obj-$(CONFIG_SND_SOC_MT8195)` emits the AFE core module; `obj-$(CONFIG_SND_SOC_MT8195_MT6359)` emits the MT6359 machine driver.
- Dependencies: standard kernel Kbuild and the listed `.o` sources; feature gating is entirely by Kconfig symbols.
- Integration role: separates reusable SoC AFE support from the board/machine driver, so clock, PCM, ADDA, ETDM, and PCM DAI code are linked into `snd-soc-mt8195-afe.o`.
- Risks: enum/object changes must stay synchronized with this list; missing a source here yields link-time omissions rather than compile-time interface errors.
- Study notes: this file establishes the compile boundary for the rest of the MT8195 files in this work item.

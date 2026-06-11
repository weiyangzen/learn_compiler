# Research: sources/bpf-next/sound/soc/cirrus/Makefile

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/cirrus/Makefile`
- Purpose: build wiring for the EP93xx ASoC pieces.
- Key symbols/config: `snd-soc-ep93xx-y := ep93xx-pcm.o`, `snd-soc-ep93xx-i2s-y := ep93xx-i2s.o`; `obj-$(CONFIG_SND_EP93XX_SOC)` and `obj-$(CONFIG_SND_EP93XX_SOC_I2S)` expose the platform and DAI modules.
- Integration/risks/study: ties directly to the `cirrus/Kconfig` symbols above. The split means the PCM helper can exist independently of the I2S controller object, but `ep93xx-i2s.c` still calls the exported PCM registration helper at probe time.

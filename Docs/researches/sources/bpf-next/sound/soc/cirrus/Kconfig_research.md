# Research: sources/bpf-next/sound/soc/cirrus/Kconfig

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/cirrus/Kconfig`
- Purpose: Kconfig entry point for Cirrus EP93xx SoC-audio support in this subtree.
- Key symbols/config: `SND_EP93XX_SOC` selects `SND_SOC_GENERIC_DMAENGINE_PCM`; `SND_EP93XX_SOC_I2S` depends on it; optional `SND_EP93XX_SOC_I2S_WATCHDOG` enables the TX-underflow IRQ workaround and defaults to `y`.
- Integration/risks/study: this file gates whether `ep93xx-pcm.c` and `ep93xx-i2s.c` are built and whether the watchdog path in `ep93xx-i2s.c` is compiled. The watchdog option is behavior-changing, not just diagnostic: it actively resets/refills TX FIFO on underflow.

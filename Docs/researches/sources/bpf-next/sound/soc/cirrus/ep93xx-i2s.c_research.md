# Research: sources/bpf-next/sound/soc/cirrus/ep93xx-i2s.c

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/cirrus/ep93xx-i2s.c`
- Purpose: EP93xx I2S CPU-DAI driver; controls clocks, register format/polarity, FIFO enable/disable, and an optional playback underflow watchdog IRQ.
- Key symbols/config: `ep93xx_i2s_enable()/disable()` bracket clock and FIFO state; `ep93xx_i2s_interrupt()` is the watchdog refill path; `ep93xx_i2s_set_dai_fmt()`, `ep93xx_i2s_hw_params()`, and `ep93xx_i2s_set_sysclk()` map ALSA params to register and clock-divisor programming.
- Integration/risks/study: depends on three named clocks (`mclk`, `sclk`, `lrclk`), optional IRQ 0 when watchdog is enabled, and the helper in `ep93xx-pcm.c` for DMAengine PCM registration. The DAI advertises only `S32_LE` (`EP93XX_I2S_FORMATS`) even though `hw_params()` contains `S16_LE`/`S24_LE` cases, and suspend/resume re-enables both directions when the component is active rather than restoring per-stream state.

# Research: sources/bpf-next/sound/soc/pxa/pxa2xx-i2s.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/pxa/pxa2xx-i2s.c`
Purpose: Legacy PXA2xx I2S CPU DAI driver with direct global state for registers, clock, format, and suspend context. Important symbols: global `pxa_i2s` struct and `i2s_reg_base`, `pxa2xx_i2s_set_dai_fmt()` choosing I2S vs left-justified and master/slave, `pxa2xx_i2s_hw_params()` programming thresholds, rate divider table, DMA bindings, and `pxa2xx_i2s_trigger()` / `shutdown()` toggling replay/record and clock enable state. Dependencies: PXA PCM DMAengine helper component, raw MMIO/clk APIs, and `PXA2XX_I2S_SYSCLK` constant. Integration role: platform driver `"pxa2xx-i2s"` that registers one symmetric-rate DAI and associated PCM callbacks. Risks/study notes: the file uses global singleton state instead of per-device state, so it is not multi-instance safe; rate programming is a hand-coded table with a comment noting 96 kHz may be inaccurate.

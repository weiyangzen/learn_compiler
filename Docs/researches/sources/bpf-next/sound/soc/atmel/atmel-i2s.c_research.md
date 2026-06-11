# Research: sources/bpf-next/sound/soc/atmel/atmel-i2s.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-i2s.c`
Purpose: Atmel I2S controller DAI plus DMAengine PCM registration. Important symbols are the register map, `gck_params[]` clock table, `atmel_i2s_hw_params()` format/master/slave handling, `atmel_i2s_switch_mck_generator()`, interrupt reporting for RX overrun/TX underrun, and optional SoC-specific `mck_init()` capability; dependencies are regmap, clocks, IRQs, OF, and DMAengine PCM. Risks/study notes: despite extensive register definitions, the runtime path only supports `SND_SOC_DAIFMT_I2S`; master-clock generation uses nearest clock-table matches; and `clk_use_no` is a manual refcount that merits scrutiny on error paths.

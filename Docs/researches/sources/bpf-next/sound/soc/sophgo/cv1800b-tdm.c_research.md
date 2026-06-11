# Research: sources/bpf-next/sound/soc/sophgo/cv1800b-tdm.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sophgo/cv1800b-tdm.c`
- Purpose: DMAengine-backed I2S/TDM controller driver for CV1800B, handling clocks, frame/slot sizing, DMA addresses, and ALSA DAI operations.
- Important symbols/config: `cv1800b_i2s_hw_params()` computes slot/frame layout, optional MCLK setup, BCLK divisor, and word length; `cv1800b_i2s_dai_set_fmt()` only accepts `SND_SOC_DAIFMT_I2S` with master/slave selection; DMA config is built from register offsets `CV1800B_TX_WR_PORT` and `CV1800B_RX_RD_PORT`.
- Dependencies/integration/risks: depends on `i2s` and `mclk` clocks, MMIO, DMAengine PCM, and DT resources. Visible risks: the DAI exposes only 1-2 channels although slot-setting helpers accept larger values; clock-divider rounding is allowed with only a warning when MCLK is not aligned.

# Research: sources/bpf-next/sound/soc/stm/stm32_i2s.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/stm/stm32_i2s.c`
- Purpose: STM32 I2S CPU DAI driver with DMAengine PCM support, optional MCLK provider, register cache handling, and runtime clock/prescaler management. Key areas are clock-divider calculation, parent clock selection, `clk_hw`-based MCLK export, IRQ/xrun handling, and DAI ops.
- Dependencies/integration: matched by `"st,stm32h7-i2s"` and `"st,stm32mp25-i2s"`, depends on regmap, reset, DMAengine PCM, ALSA DAI/component registration, and optionally x8k/x11k parent clocks plus an OF clock provider.
- Risks/study notes: only one `substream` pointer is stored even though both playback and capture DAIs are exposed, so full-duplex error reporting can target the last-started stream; start enables both RX and TX DMA bits regardless of direction; the driver constrains most non-DSP formats to 2 channels and only visibly programs 16- or 32-bit sample widths.

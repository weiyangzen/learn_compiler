# Research: sources/bpf-next/sound/soc/au1x/i2sc.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/i2sc.c`
- Purpose: CPU DAI driver for the older Au1000/Au1500/Au1100 I2S controller.
- Important symbols: `CFG_*` bits control format, inversions, FIFO enables, and sample size; `au1xi2s_set_fmt()` translates ASoC DAI format into controller config; `au1xi2s_trigger()` powers the block up/down and enables TX or RX FIFO.
- Dependencies/integration: requires platform resources for MMIO and two DMA channels; DAI startup passes DMA IDs to the PCM DMA component; PM hooks only power down the controller.
- Risks: comments say the controller clock must already be `256x` sample rate, but the driver itself never negotiates or validates that; it only supports provider clocking in `set_fmt()`; format handling uses older `MSB/LSB` naming rather than newer explicit left/right-justified terminology.
- Study notes: `hw_params()` only stores the sample-size bits in `ctx->cfg`; actual hardware programming is deferred to trigger-time power-up.

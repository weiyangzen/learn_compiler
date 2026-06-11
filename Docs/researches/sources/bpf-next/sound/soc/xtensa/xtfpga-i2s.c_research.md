# Research: sources/bpf-next/sound/soc/xtensa/xtfpga-i2s.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/xtensa/xtfpga-i2s.c`
- Purpose: combined CPU DAI plus PCM platform driver for the Cadence/Xtensa FPGA I2S controller, using PIO from ALSA DMA area into the hardware FIFO and threaded IRQ refill.
- Important symbols: `struct xtfpga_i2s` tracks regmap/clock, active substream under RCU, FIFO thresholds, and a format-specific `tx_fn`; macro-generated `xtfpga_pcm_tx_*()` functions push mono/stereo 16/32-bit frames into FIFO; `xtfpga_pcm_refill_fifo()` and `xtfpga_i2s_threaded_irq_handler()` manage level/underrun IRQs and TX enable; `xtfpga_i2s_hw_params()` sets resolution, clock ratio, and FIFO trigger level.
- Dependencies/integration: self-contained ALSA component+DAI; uses regmap MMIO, runtime PM, and threaded shared IRQ. No separate DMA engine driver despite using managed PCM buffers.
- Risks: playback-only in visible code; PIO refill relies on estimated FIFO level, so mistakes can underrun or stall. The TX helper writes both channel words to `CHAN0_DATA`, which appears intentional for FIFO push semantics but is non-obvious.
- Study notes: this file mixes control-plane DAI operations with data-plane PCM logic. The RCU comment around `tx_substream` is central to its concurrency model.

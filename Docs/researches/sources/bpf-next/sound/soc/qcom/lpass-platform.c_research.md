# Research: sources/bpf-next/sound/soc/qcom/lpass-platform.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-platform.c`
- Purpose: generic ALSA SoC PCM/platform driver for LPASS DMA-backed streams across MI2S, HDMI/DP, RXTX codec DMA, and VA codec DMA.
- Important symbols/configuration: three `snd_pcm_hardware` profiles (`lpass_platform_pcm_hardware`, `_rxtx_hardware`, `_va_hardware`); component ops implement open/close/hw_params/hw_free/prepare/trigger/pointer/mmap/new/suspend/resume/copy.
- Core flow:
  - `open()` allocates `lpass_pcm_data`, asks variant for a DMA channel, selects the right regmap/substream array by `dai_id`, resets DMACTL for MI2S/HDMI, and assigns runtime constraints.
  - `hw_params()` programs burst/FIFO/interface fields and derives `wpscnt` from bit width + channel count.
  - `prepare()` writes DMA base/buffer/period registers and enables DMA.
  - `trigger()` toggles DMA enable/dynamic clock and enables/disables the relevant IRQ bank.
  - IRQ handlers fan back into `lpass_dma_interrupt_handler()` for period/xrun/error processing.
- Dependencies: regmap/regcache, ALSA SoC PCM runtime helpers, DAI ID ranges from dt-bindings, variant field tables from `lpass.h`, register macros from `lpass-lpaif-reg.h`.
- Integration role: common execution engine beneath multiple SoC LPASS CPU drivers; variant data decides register shapes while this file owns runtime sequencing.
- Risks:
  - `case LPASS_CDC_DMA_VA_TX0 ... LPASS_CDC_DMA_VA_TX0` in `hw_params()` only covers one VA TX DAI ID, likely leaving higher VA TX IDs outside the intended branch.
  - Stop path for RXTX/VA codec DMA sets `val_irqen = LPAIF_IRQ_ALL(ch)` instead of `0`, unlike MI2S/HDMI, so IRQs may remain enabled after stop.
  - `lpass_platform_rxtxif_irq()` and `lpass_platform_vaif_irq()` do not check `regmap_read()` failure before using `irqs`.
- Study notes: `__lpass_get_dmactl_handle()`, `__lpass_get_id()`, and `__lpass_get_regmap_handle()` are the key dispatch helpers to understand first.

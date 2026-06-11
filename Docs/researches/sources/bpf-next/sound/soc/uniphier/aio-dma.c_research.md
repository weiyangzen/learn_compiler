# Research: sources/bpf-next/sound/soc/uniphier/aio-dma.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-dma.c`
- Purpose: ALSA SoC PCM/compress DMA glue for UniPhier AIO. It owns PCM hw caps, IRQ dispatch, ring-buffer synchronization, trigger/pointer/mmap hooks, and component/platform registration.
- Important symbols: `uniphier_aiodma_hw` constrains period/buffer sizes; `aiodma_pcm_irq()` and `aiodma_compr_irq()` advance thresholds and notify ALSA; `uniphier_aiodma_prepare()` programs DMA channel/ring buffer; `uniphier_aiodma_trigger()` only handles `START`/`STOP`; `uniphier_aiodma_soc_register_platform()` sets up MMIO regmap, shared IRQ, and component registration.
- Dependencies/integration: depends heavily on helpers declared in `aio.h` (`aiodma_*`, `uniphier_aio_compress_ops`) plus ALSA core/ASoC APIs and platform IRQ/regmap infrastructure. It is the runtime transfer layer under the SoC-specific AIO topology files.
- Risks: trigger ignores other common commands (`PAUSE`, `RESUME`, `SUSPEND`) except warning; IRQ path assumes `sub->substream` and/or `sub->cstream` are valid when `running`; `mmap` remaps `runtime->dma_addr` directly, so DMA allocation/mask correctness is critical.
- Study notes: the core state variable is `sub->threshold`, updated under `sub->lock`; playback/capture position comes from `rd_offs` vs `wr_offs` depending on `PORT_DIR_OUTPUT`.

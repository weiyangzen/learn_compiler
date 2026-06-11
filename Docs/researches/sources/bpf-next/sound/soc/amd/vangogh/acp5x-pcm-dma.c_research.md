# Research: sources/bpf-next/sound/soc/amd/vangogh/acp5x-pcm-dma.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x-pcm-dma.c`
- Purpose: ACP5x PCM DMA/IRQ backend for VanGogh SP and HS I2S interfaces, with ALSA component implementation and suspend/resume reprogramming.
- Important symbols/config: `i2s_irq_handler()`, `config_acp5x_dma()`, `acp5x_dma_open()/hw_params()/pointer()/close()`, `acp5x_pcm_resume()`, playback/capture capability tables.
- Dependencies/integration: platform device `"acp5x_i2s_dma"` from the PCI driver; CPU DAI and machine driver choose `I2S_SP_INSTANCE` vs `I2S_HS_INSTANCE`; shared state lives in `struct i2s_dev_data`.
- Risks/study notes: resume path separately restores HS and SP playback/capture streams, plus TDM format bits, then reenables interrupts. Like Raven, the driver uses a shared IRQ and substream pointer bookkeeping rather than per-stream interrupt objects.

# Research: sources/bpf-next/sound/soc/atmel/atmel-pcm-dma.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel-pcm-dma.c`
Purpose: DMAengine-based PCM helper for SSC-backed Atmel DAIs. Important symbols are `atmel_pcm_dma_hardware`, `atmel_pcm_configure_dma()`, the overrun/underrun-only `atmel_pcm_dma_irq()`, and exported `atmel_pcm_dma_platform_register()`; it depends on `atmel-pcm.h`, `linux/atmel-ssc.h`, and `snd_dmaengine_pcm`. Integration role is purely as the DMA backend selected by `atmel_ssc_dai.c` when the SSC platform says `use_dma`.

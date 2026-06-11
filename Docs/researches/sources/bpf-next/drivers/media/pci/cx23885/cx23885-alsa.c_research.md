# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-alsa.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-alsa.c`
- Purpose: implements ALSA PCM capture for cx23885 analog audio using SRAM/RISC DMA into a vmalloc-backed scatterlist buffer.
- Important symbols: module params `disable_analog_audio` and `audio_debug`; DMA helpers `cx23885_alsa_dma_init/map/unmap/free`; board-facing DMA control `cx23885_start_audio_dma()`/`cx23885_stop_audio_dma()`; IRQ handler `cx23885_audio_irq()`; ALSA callbacks `snd_cx23885_*`; registration hooks `cx23885_audio_register()` and `cx23885_audio_unregister()`.
- Dependencies: ALSA core/PCM APIs, cx23885 SRAM/RISC helpers, DMA mapping, vmalloc/page conversion, and chip interrupt register definitions.
- Integration role: independent capture path for analog audio, separate from MPEG encoder and DVB paths, but sharing cx23885 DMA and IRQ infrastructure.
- Risks: uses vmalloc plus SG DMA, so buffer lifetime and mapping correctness matter; `snd_cx23885_hw_params()` assumes power-of-two period count; IRQ error handling mostly logs/resets and may not recover more complex faults; `cx23885_audio_unregister()` assumes `dev->audio_dev` is valid.
- Study notes: the hardware forces unusual period sizing constraints because the FIFO wants exactly four lines per period.

# Research: sources/bpf-next/drivers/media/pci/cx25821/cx25821-alsa.c

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/cx25821-alsa.c`
Purpose: ALSA capture driver for CX25821 audio DMA, including PCM setup, vmalloc/SG DMA buffer handling, RISC program generation hookup, and interrupt-driven period completion. Important symbols: `cx25821_audio_buffer`, `cx25821_audio_dev`, `_cx25821_start_audio_dma`, `_cx25821_stop_audio_dma`, `cx25821_aud_irq`, PCM callbacks, `cx25821_audio_initdev`, `late_initcall(cx25821_alsa_init)`. Dependencies/integration: depends on `cx25821-core` for SRAM/RISC helpers and register definitions, ALSA core/PCM APIs, PCI IRQs, and the V4L2-owned `struct cx25821_dev` discovered by iterating devices under the `"cx25821"` PCI driver. Risks: module-level `debug` logging is inconsistent, `snd_cx25821_pointer()` assumes periods are power-of-two, probe is late and separate from PCI probe, and error handling is uneven; audio startup uses magic register values and a 100 ms delay. Study notes: the main path is `audio_initdev -> hw_params -> cx25821_risc_databuffer_audio -> trigger(start) -> IRQ -> snd_pcm_period_elapsed`.

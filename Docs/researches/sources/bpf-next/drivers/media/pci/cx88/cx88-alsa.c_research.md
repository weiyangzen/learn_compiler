# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-alsa.c

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-alsa.c`
- Purpose: ALSA capture driver for cx2388x PCI function `#1`, using downstream audio DMA into an ALSA PCM capture stream.
- Important symbols: `struct cx88_audio_dev`, `struct cx88_audio_buffer`; DMA lifecycle helpers `cx88_alsa_dma_init/map/unmap/free`, `dsp_buffer_free`; hardware control `_cx88_start_audio_dma`, `_cx88_stop_audio_dma`; IRQ handlers `cx8801_irq` and `cx8801_aud_irq`; ALSA ops `snd_cx88_pcm_open/hw_params/hw_free/trigger/pointer`; mixer controls for volume, mute, source switch, and WM8775 ALC.
- Dependencies: shared core APIs from `cx88.h`/`cx88-reg.h`, SRAM channel `SRAM_CH25`, RISC builder `cx88_risc_databuffer`, ALSA core/PCM/control APIs, PCI DMA mapping, and optional WM8775 audio subdevice control.
- Integration role: separate PCI driver bound to device IDs `14f1:8801` and `14f1:8811`, but it shares the underlying `cx88_core` via `cx88_core_get/put`. It programs audio IRQs and downstream DMA independently of the analog/video driver.
- Risks: `snd_cx88_hw_params()` frees `buf` on failure but does not visibly clean up partially allocated `vaddr`/`sglist`/RISC state on every error path; period arithmetic assumes periods are powers of two; IRQ loop protection disables audio interrupts after repeated storms; the driver fixes sample format/rate to 48 kHz stereo S16_LE only.
- Study notes: read this together with `cx88_core.c`’s SRAM/RISC helpers. The key runtime path is `hw_params -> risc program -> trigger START -> IRQ period_elapsed`.

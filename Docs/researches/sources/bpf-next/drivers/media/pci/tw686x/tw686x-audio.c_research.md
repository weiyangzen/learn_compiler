# Research: sources/bpf-next/drivers/media/pci/tw686x/tw686x-audio.c

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-audio.c`
- Purpose: ALSA PCM capture support for TW686x audio channels, including DMA buffer rotation, PCM ops, and audio IRQ completion.
- Important symbols/config: `AUDIO_CHANNEL_OFFSET`; IRQ handler `tw686x_audio_irq`; ALSA hardware caps `tw686x_capture_hw`; PCM ops (`tw686x_pcm_open/close/prepare/trigger/pointer`); DMA allocation helpers; public init/free entry points `tw686x_audio_init`, `tw686x_audio_free`.
- Dependencies: ALSA core/PCM APIs, TW686x register helpers/macros (`reg_read`, `reg_write`, `ADMA_*`, `AUDIO_CONTROL*`), per-device/channel structs from `tw686x.h`, DMA mode constants and helper functions not shown in this subset.
- Integration role: exposes one mono capture substream per hardware channel, manages ping/pong DMA buffers, and advances ALSA periods from device IRQs.
- Risks: audio parameters are global to the device (`dev->audio_rate`, `dev->period_size`), so per-channel streams cannot choose independent settings; `dev->audio_enabled` is a single global flag, and stop/start paths toggle it without visible refcounting across channels; memcpy DMA mode does a `memcpy` in IRQ context for each completed period.
- Study notes: in non-memcpy mode, ALSA runtime buffers are DMA targets directly and IRQ code just reprograms the next period address; in memcpy mode, the driver allocates coherent ping/pong buffers and copies completed periods into ALSA memory before calling `snd_pcm_period_elapsed()`.

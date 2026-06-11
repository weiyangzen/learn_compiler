# Research: sources/bpf-next/sound/sh/aica.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/sh/aica.c`
Purpose: Dreamcast Yamaha AICA ALSA PCM driver, including firmware loading, SPU memory programming, DMA scheduling, timer-driven period handling, and simple mixer controls.

- Important symbols: SPU helpers (`spu_write_wait`, `spu_memset`, `spu_memload`, `spu_reset`), PCM ops (`snd_aicapcm_pcm_*`), DMA work/timer path (`run_spu_dma`, `aica_period_elapsed`), firmware loader `load_aica_firmware()`, and platform glue `snd_aica_probe()/aica_init()`.
- Dependencies: Dreamcast SH platform DMA (`dma_xfer`, `dma_wait_for_completion`), fixed MMIO addresses from `aica.h`, firmware file `aica_firmware.bin`, platform device registration, and ALSA PCM/control APIs.
- Integration role: registers a synthetic platform device with memory resources, loads ARM7 firmware into SPU RAM at module init, then exposes one playback PCM and two simple controls (`PCM Playback Switch`, `PCM Playback Volume`).
- Risks: timer/workqueue synchronization is subtle; `snd_aicapcm_pcm_trigger(STOP)` only halts the channel and relies on `.sync_stop` for timer/work cleanup; several mixer controls are marked TODO and not stateful; direct `local_irq_save` around MMIO/DMA sequencing suggests tight hardware timing assumptions.
- Study notes: understand startup as firmware load first, then PCM open allocates `struct aica_channel`, first DMA fill primes all periods, subsequent timer ticks schedule period DMA and `snd_pcm_period_elapsed()`.

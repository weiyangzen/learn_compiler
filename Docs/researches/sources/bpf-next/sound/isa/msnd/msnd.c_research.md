# Research: sources/bpf-next/sound/isa/msnd/msnd.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/msnd/msnd.c`
- Purpose: shared ALSA core for Turtle Beach MultiSound cards. It handles DSP command transport, IRQ enable/disable, queue management in shared SRAM, and ALSA PCM playback/capture ops.
- Important symbols: `snd_msnd_init_queue()`, `snd_msnd_send_dsp_cmd()`, `snd_msnd_send_word()`, `snd_msnd_upload_host()`, `snd_msnd_enable_irq()/disable_irq()/force_irq()`, `snd_msnd_DAPQ()`/`snd_msnd_DARQ()`, `snd_msnd_pcm()`.
- PCM integration: `snd_msnd_playback_*` and `snd_msnd_capture_*` expose fixed MMIO-backed DMA areas from `mappedbase`; `prepare()` rewrites DSP queue descriptors, `trigger()` sends `HDEX_*` commands, `pointer()` reports `playDMAPos`/`captureDMAPos` updated by interrupts in `msnd_pinnacle.c`.
- Dependencies: Linux port I/O (`inb/outb`), MMIO queue descriptors (`readw/writew`), ALSA PCM core, and register/layout constants from [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h).
- Risks: IRQ refcount can go negative in `snd_msnd_disable_irq()` and still proceeds; `snd_msnd_dsp_write_flush()` sleeps based on estimated period timing rather than explicit DSP completion; `snd_msnd_DAPQ()` uses a `static int play_banks_submitted`, which is shared across devices/cards, not per-device.
- Study notes: playback and capture use 2-3 SRAM banks with descriptors in `DAPQ_DATA_BUFF`/`DARQ_DATA_BUFF`; the exported helpers are the API boundary consumed by probe/reset/mixer logic elsewhere.

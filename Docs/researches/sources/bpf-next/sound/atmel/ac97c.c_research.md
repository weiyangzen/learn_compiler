# Research: sources/bpf-next/sound/atmel/ac97c.c

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/atmel/ac97c.c`
- Purpose: ALSA driver for Atmel AC97C using the Atmel PDC for buffer progression, with AC97 mixer access, PCM stream setup, IRQ handling, and platform probe/remove.
- Important symbols/config: `struct atmel_ac97c` tracks shared duplex restrictions in `cur_rate`/`cur_format`; `*_prepare()` programs channel assignment, endianness, variable-rate AC97 registers, and the first two PDC descriptors; `atmel_ac97c_interrupt()` reloads next-period DMA descriptors and signals `snd_pcm_period_elapsed()`.
- Dependencies/integration: depends on clocks, platform MMIO/IRQ, Atmel PDC registers, AC97 bus/mixer core, and local register macros from `ac97c.h`; probe creates one ALSA card, AC97 bus, mixer, and duplex PCM.
- Risks/study notes: playback and capture both manipulate shared channel-A control state (`CAMR`) and rely on `opened`/`cur_*` bookkeeping to keep duplex consistent; manual resource management uses legacy `clk_get`, `ioremap`, and `request_irq`, so unwind paths deserve attention during maintenance.

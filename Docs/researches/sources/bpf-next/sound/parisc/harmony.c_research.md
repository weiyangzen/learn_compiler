# Research: sources/bpf-next/sound/parisc/harmony.c

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/parisc/harmony.c`
Purpose: ALSA driver for HP Harmony audio on PA-RISC/LASI systems. It implements PCM playback/capture, interrupt-driven buffer advancement, mixer controls, and probe/remove logic.

Important symbols/configuration: rate table `snd_harmony_rates` plus `rate_bits`; two `snd_pcm_hardware` capability structs with fixed `BUF_SIZE` periods and up to `MAX_BUFS`; trigger/prepare/open/close/pointer ops for playback and capture; `snd_harmony_interrupt()` handling `HARMONY_DSTATUS_PN/RN`; mixer control builders using `HARMONY_VOLUME` and custom input-route control. `snd_harmony_create()` maps registers and requests IRQ; `snd_harmony_pcm_init()` allocates graveyard/silence DMA and managed PCM buffers.

Dependencies/integration: depends on ALSA core/PCM/control APIs, PARISC device model, DMA pages, and register definitions in `harmony.h`. The driver is half-duplex at runtime: playback trigger refuses if capturing, and capture trigger refuses if playing.

Risks: the driver mixes lock helpers (`guard`, `scoped_guard`) with helper functions that also take locks, so lock ordering matters. Pointer callbacks use raw current-address subtraction and return `0` on out-of-range instead of normal wrap handling. The hardware periods are fixed to `PAGE_SIZE`, which simplifies DMA but narrows ALSA negotiation. Silence/graveyard buffers persist for driver lifetime, so failures after one allocation can leak until driver teardown.

Study notes: start with the interrupt path and the `st` state machine. The driver’s design is “hardware-next-buffer registers + period elapsed callback”, with graveyard/silence DMA used as safe fallbacks when no real stream is active.

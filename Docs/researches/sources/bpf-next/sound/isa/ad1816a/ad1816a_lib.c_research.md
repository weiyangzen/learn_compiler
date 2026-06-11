# Research: sources/bpf-next/sound/isa/ad1816a/ad1816a_lib.c

Source group: `group-004228-4f055c1a2d08`
Grouped report: `Docs/researches/groups/group-004228-4f055c1a2d08_research.md`

## `sources/bpf-next/sound/isa/ad1816a/ad1816a_lib.c`
Purpose: hardware-facing implementation for AD1816A-family codecs, covering register I/O, PCM engine, timer, interrupt handling, probe, power management, and mixer controls.

- Important symbols: `snd_ad1816a_busy_wait()` gates all register access on chip readiness; `snd_ad1816a_read()/write()` implement indirect register protocol; `snd_ad1816a_create()` reserves port/IRQ/DMA and initializes chip state; `snd_ad1816a_pcm()`, `snd_ad1816a_timer()`, and `snd_ad1816a_mixer()` expose ALSA interfaces.
- PCM path: `snd_ad1816a_*_prepare()` programs ISA DMA and sample rate/base counts; `snd_ad1816a_trigger()` toggles playback/capture enable bits; pointer callbacks read ISA DMA position; interrupt handler dispatches `snd_pcm_period_elapsed()` and timer ticks based on pending bits.
- Mixer/control model: custom `SINGLE`/`DOUBLE` control macros pack register metadata into `private_value`; controls directly read/write codec registers under `chip->lock`; TLV dB scales are declared for ALSA userspace volume mapping.
- Dependencies: ALSA PCM/timer/control layers, ISA DMA helpers (`snd_dma_program`, `snd_dma_pointer`), raw port I/O, `struct snd_ad1816a` layout from the public header.
- Integration role: the reusable backend consumed by `ad1816a.c`; top-level code only provides resources and optional adjunct devices, while this file defines all codec behavior.
- Risks: busy-wait polling is synchronous and can stall for ~10 ms per access on misbehaving hardware. `snd_ad1816a_interrupt()` always returns `IRQ_HANDLED` once entered and clears interrupt status after callbacks, so spurious/shared-IRQ discrimination is weak. Base count uses `period_bytes / 4 - 1`, so period granularity assumptions are hardware-specific.
- Study notes: `chip->mode` serializes playback/capture/timer opens. PM save/restore snapshots 48 indirect registers into `chip->image[]`. `snd_ad1816a_probe()` only decodes version IDs to coarse hardware enums; unknown versions still proceed as generic AD1816A.

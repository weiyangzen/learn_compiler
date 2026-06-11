# Research: sources/bpf-next/sound/oss/dmasound/dmasound_paula.c

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/oss/dmasound/dmasound_paula.c`
Purpose: Amiga Paula backend for the OSS DMA sound core. It adapts core queueing and translation logic to Paula’s audio DMA channels and Amiga-specific chip memory/interrupts.

Important symbols/configuration: `machAmiga` populates the `MACHINE` vtable, `transAmiga` supplies format translators, and defaults come from `def_hard`/`def_soft`. `AmiInit()` derives Paula period from `dmasound.soft.speed`, `AmiSetFormat()` switches 8-bit vs pseudo-14-bit paths, `AmiPlay()/AmiInterrupt()` implement frame scheduling, and `AmiMixerIoctl()` exposes only volume/treble mixer controls. `write_sq_block_size_half/_quarter` are precomputed layout helpers for stereo/14-bit packing.

Dependencies/integration: depends on Amiga platform APIs (`amiga_chip_alloc`, `amiga_custom`, `IRQ_AMIGA_AUD0`, `ZTWO_PADDR`, CIA/heartbeat hooks) plus the exported mu-law/A-law tables from `dmasound_core.c`. It plugs into the core by setting `dmasound.mach` in `amiga_audio_probe()` and then calling `dmasound_init()`.

Risks: translation code does a lot of per-byte/per-sample `get_user()` work, so CPU cost is high. Pseudo-14-bit output only works at full volume; otherwise the driver silently falls back to 8-bit playback. Heartbeat and low-pass filter share hardware lines, so sound side effects depend on platform heartbeat configuration. State reporting uses bounded `space` only after writing, not before each append.

Study notes: this backend’s main complexity is memory layout, not format negotiation. The translator functions physically split samples across Paula channels, so understanding `AmiPlayNextFrame()` is key to understanding why the buffer packing helpers exist.

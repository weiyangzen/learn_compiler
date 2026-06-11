# Research: sources/bpf-next/sound/ppc/snd_ps3.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/snd_ps3.c`
- Purpose: full ALSA playback driver for PS3 audio hardware, using MMIO, LV1/PS3 hypervisor services, PS3 AV setting control, and a staged DMA engine feeding serial/SPDIF output.
- Important symbols: global singleton `the_card`; `snd_ps3_program_dma()` fills eight DMA channels in 4-stage stereo bursts; `snd_ps3_interrupt()` handles buffer-empty/underflow recovery; `snd_ps3_set_avsetting()` maps ALSA rate/format to `ps3av` settings; probe/remove manage MMIO, DMA region, IRQ, PCM, and null buffer.
- Dependencies: PS3 platform bus, LV1 calls, `ps3av` audio APIs, ALSA PCM/control core, DMA mapping, and register macros from `snd_ps3_reg.h`.
- Integration role: standalone PowerPC ALSA driver enabled by `CONFIG_SND_PS3`; exposes one playback-only PCM device named `"SPDIF"` plus IEC958 controls.
- Risks: singleton global design assumes one device. DMA stop/clear recovery is timing-sensitive and may force-stop transfers. Silent prefill and start-delay directly trade startup latency for lock stability.
- Study notes: ALSA buffer is treated as non-interleaved stereo halves in memory, matching how DMA source pointers for L/R are managed. SPDIF status bytes are user-modifiable via controls and are applied when AV settings change.

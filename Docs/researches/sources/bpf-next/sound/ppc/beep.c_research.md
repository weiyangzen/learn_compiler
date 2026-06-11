# Research: sources/bpf-next/sound/ppc/beep.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/beep.c`
- Purpose: implements the legacy PowerMac beep as a PCM-driven synthesized tone plus an ALSA mixer control for beep volume.
- Important symbols: `struct pmac_beep` stores synthesized waveform state and DMA buffer; `snd_pmac_beep_event()` handles `EV_SND` bell/tone events, generates stereo samples into a coherent DMA buffer, and starts playback through `snd_pmac_beep_dma_start()`.
- Dependencies: input subsystem, DMA coherent allocation, ALSA control layer, and PMac DMA helpers from `pmac.c`.
- Integration role: optional feature attached from `powermac.c` after PCM init; uses the main playback DMA engine when no PCM playback/capture is active.
- Risks: beep playback is refused while PCM streams are running, and it shares playback hardware state. The fixed waveform and buffer size imply coarse tone synthesis.
- Study notes: the buffer is stereo-interleaved 16-bit samples at `22050 Hz`; volume is stored as 0..100 and applied by scaling a precomputed 256-sample waveform table.

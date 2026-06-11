# Research: sources/bpf-next/sound/isa/gus/gus_pcm.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_pcm.c`
- Implements GF1 “PCM” support using synthesizer voices plus DRAM uploads for playback, and native GF1 record DMA for capture on supported boards.
- `struct gus_pcm_private` tracks reserved voices, on-card memory, buffer geometry, DMA in-flight count, and final ramped volume state. Playback writes audio into GF1 DRAM via DMA or poke path, then drives one or two voices with loop/end/ramp IRQs to emulate continuous PCM.
- Important routines: `snd_gf1_pcm_playback_hw_params()` reserves memory and voices; `snd_gf1_pcm_trigger_up()` programs voice registers; `snd_gf1_pcm_interrupt_wave()` advances period boundaries; `snd_gf1_pcm_capture_*()` configure record DMA and restart each period from the DMA-read IRQ handler.
- Depends heavily on `gus_dma`, `gus_mem`, `gus_reset`, `gus_io`, and ALSA PCM APIs. `snd_gf1_pcm_new()` creates the ALSA PCM device, buffers, and volume control.
- Risks/study notes: playback is noninterleaved and uses a custom copy/fill path tied to on-card DRAM; capture only supports 8-bit formats here. There is substantial state coupling between voice IRQs, DMA completion, and runtime buffer geometry.

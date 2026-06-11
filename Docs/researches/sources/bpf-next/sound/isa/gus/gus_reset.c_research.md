# Research: sources/bpf-next/sound/isa/gus/gus_reset.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_reset.c`
- GF1 reset/start/stop path plus default interrupt-handler installation and voice allocation/free logic.
- `snd_gf1_set_default_handlers()` assigns no-op/ack handlers for MIDI, timers, DMA, and per-voice callbacks. `snd_gf1_hw_start()` performs chip reset, enhanced-mode setup, voice/LFO initialization, default sample setup, and final IRQ/DAC enable.
- Voice lifecycle is centralized in `snd_gf1_alloc_voice()` / `snd_gf1_free_voice()` with simple first-fit allocation across 32 hardware voices and special accounting for PCM-reserved voices.
- Integration role: used by main init, suspend/resume, PCM, synth, and IRQ code; it is the authoritative place for bringing the GF1 back to a known state.
- Risks/study notes: stop paths intentionally ramp voices down outside interrupt context to avoid clicks. Many functions mix hardware reset with software bookkeeping; resume carefully preserves software state by using `snd_gf1_hw_start(..., false)`.

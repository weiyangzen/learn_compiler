# Research: sources/bpf-next/include/sound/emux_synth.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/emux_synth.h`
- Purpose: generic EMUX wavetable synthesizer framework shared by EMU8000/EMU10K1-style backends.
- Important symbols/configuration: `struct snd_emux_operators` callback table; resource constants like `SNDRV_EMUX_MAX_PORTS` and `SNDRV_EMUX_MAX_VOICES`; core structs `snd_emux`, `snd_emux_port`, `snd_emux_voice`, and optional `snd_emux_effect_table`; update flags such as `SNDRV_EMUX_UPDATE_VOLUME` and `SNDRV_EMUX_UPDATE_PITCH`; exported lifecycle helpers `snd_emux_new/register/free()`.
- Dependencies: ALSA sequencer, soundfont, OSS, virmidi, and the legacy compatibility header.
- Integration role: hardware-neutral sequencer/soundfont engine with hardware-specific operator hooks underneath.
- Risks: broad callback surface means backend correctness depends on many optional behaviors lining up. Voice state is concurrent and protected by both spinlocks and mutexes. The compile-time `SNDRV_EMUX_USE_RAW_EFFECT` flag alters structure contents and behavior.
- Study notes: the abstraction boundary is clear: `snd_emux_*` owns MIDI/sequencer policy and memory bookkeeping, while backend `ops` own actual voice/sample hardware programming.

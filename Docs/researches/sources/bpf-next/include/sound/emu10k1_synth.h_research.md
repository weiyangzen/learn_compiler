# Research: sources/bpf-next/include/sound/emu10k1_synth.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/emu10k1_synth.h`
- Purpose: small adapter header for exposing the EMU10K1 wavetable synth through the common EMUX sequencer layer.
- Important symbols/configuration: sequencer device ID `SNDRV_SEQ_DEV_ID_EMU10K1_SYNTH`; `struct snd_emu10k1_synth_arg`; `EMU10K1_MAX_MEMSIZE`.
- Dependencies: includes `sound/emu10k1.h` and `sound/emux_synth.h`.
- Integration role: passes chip pointer and synth resource limits into sequencer device registration.
- Risks: mostly an ABI shim; wrong `max_voices`/memory assumptions would affect synth behavior rather than streaming PCM.
- Study notes: read this after `emux_synth.h`, not before.

# Research: sources/bpf-next/sound/pci/emu10k1/emu10k1_callback.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_callback.c`
- WaveTable synth voice-management backend for EMU10K1. It implements the `snd_emux_operators` callbacks for voice allocation, start/trigger/release/terminate/free, register updates, and pitch/LFO computations.
- Important symbols: `emu10k1_ops`, `snd_emu10k1_ops_setup()`, `snd_emu10k1_synth_get_voice()`, `lookup_voices()`, `get_voice()`, `start_voice()`, `trigger_voice()`, `release_voice()`, `terminate_voice()`, `free_voice()`, `make_fmmod()`, `make_fm2frq2()`.
- Dependencies: EMU synth core types (`snd_emux`, `snd_emux_voice`), EMU register write helpers, sample memory blocks, and MIDI controller state.
- Integration role: translates generic `snd_emux` synth events into EMU hardware voice programming.
- Risks: heavy reliance on voice state bookkeeping and on-chip register semantics. `start_voice()` mutates sample address fields after mapping memory, so bad mapping or reuse semantics would break playback. Some comments explicitly note broken edge cases in synth handling.
- Study notes: `lookup_voices()` encodes voice-stealing policy; `start_voice()` shows the full hardware register programming sequence.

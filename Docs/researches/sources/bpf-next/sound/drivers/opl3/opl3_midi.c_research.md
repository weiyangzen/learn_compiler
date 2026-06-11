# Research: sources/bpf-next/sound/drivers/opl3/opl3_midi.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_midi.c`
Purpose: MIDI-event engine for OPL synth playback, covering volume/pitch conversion, voice allocation, note lifecycle, controller handling, and timer-based fixed-duration note-off.

Key symbols/config: `opl3_volume_table` and `opl3_note_table`; `snd_opl3_calc_volume()` and `snd_opl3_calc_pitch()` translate MIDI semantics to FM register fields; `opl3_get_voice()` chooses 2-op/4-op voices; `snd_opl3_note_on/off()`, `snd_opl3_control()`, `snd_opl3_timer_func()` drive runtime behavior.

Dependencies: patch lookup/loading from `opl3_synth.c`, drum support from `opl3_drums.c`, channel/controller state from ALSA sequencer MIDI helpers, shared state in `struct snd_opl3`.

Integration role: bound into `opl3_ops` by `opl3_seq.c` and also used indirectly by OSS-sequencer emulation.

Risks/study notes: allocation policy is heuristic and time-based, not fairness-based; `use_internal_drums` globally diverts note-on/off on drum channels; extra-program chaining via `fm->modes` is limited to one extra allocation to avoid loops; state is highly mutable under `voice_lock`, so voice bookkeeping bugs would be audible.

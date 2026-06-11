# Research: sources/bpf-next/sound/drivers/opl4/opl4_seq.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl4/opl4_seq.c`
Purpose: ALSA sequencer wrapper for the OPL4 wavetable synth.

Key symbols/config: module param `volume_boost`; subscription callbacks `snd_opl4_seq_use/unuse`; local MIDI-op table `opl4_ops`; `snd_opl4_seq_probe()` verifies YRW801 ROM, creates a MIDI channel set and a sequencer client/port.

Dependencies: ALSA sequencer APIs, `snd_yrw801_detect()`, synth callbacks from `opl4_synth.c`.

Integration role: creates the OPL4 wavetable sequencer client only on supported ROM-equipped hardware and routes MIDI events into the wavetable synth engine.

Risks/study notes: in `snd_opl4_seq_use()`, `opl4->used++` happens before `snd_opl4_seq_use_inc()`, and an early error return would leave `used` incremented; sequencer support is unavailable on `OPL3_HW_OPL4_ML` per the library-side gating.

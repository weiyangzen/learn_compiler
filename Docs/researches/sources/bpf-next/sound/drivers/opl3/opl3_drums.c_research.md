# Research: sources/bpf-next/sound/drivers/opl3/opl3_drums.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_drums.c`
Purpose: implements internal OPL2/OPL3 percussion mode, mapping MIDI drum notes to the chip’s fixed percussion voices.

Key symbols/config: `snd_opl3_drum_table[47]` maps MIDI notes 35..81 to percussion bits; static `snd_opl3_drum_voice` and `snd_opl3_drum_note` presets define operators/register values for bass drum, hi-hat, snare, tom, cymbal; exported entry points are `snd_opl3_load_drums()` and `snd_opl3_drum_switch()`.

Dependencies: `struct snd_opl3`, register constants and `snd_opl3_regmap` from `opl3_voice.h`, `snd_opl3_calc_volume()` from `opl3_midi.c`.

Integration role: loaded by the sequencer path when `use_internal_drums` is enabled; programs fixed percussion voices and toggles the `OPL3_REG_PERCUSSION` register during note on/off.

Risks/study notes: entirely table-driven and hard-coded to the chip’s percussion layout; only notes 35..81 are handled; pan logic is coarse threshold-based and tied to GM pan values.

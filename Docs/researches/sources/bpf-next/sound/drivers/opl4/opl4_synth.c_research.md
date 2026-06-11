# Research: sources/bpf-next/sound/drivers/opl4/opl4_synth.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl4/opl4_synth.c`
Purpose: wavetable MIDI synthesis engine for OPL4, including pitch/volume math, voice allocation, note on/off, per-channel controller updates, and GM/GS-oriented behavior.

Key symbols/config: large pitch and attenuation tables (`snd_opl4_pitch_map`, `snd_opl4_volume_table`); voice/iterator helpers `snd_opl4_do_for_{note,channel,all}`; register update helpers for volume, pan, vibrato, pitch, tone params; voice allocator `snd_opl4_get_voice()`; public entry points `snd_opl4_note_on/off`, `snd_opl4_control`, `snd_opl4_sysex`, `snd_opl4_synth_reset/shutdown`.

Dependencies: `opl4_local.h`, ALSA MIDI-channel state, and static instrument definitions from `yrw801.c`.

Integration role: consumes sequencer MIDI events and translates them into OPL4 voice/register programming against the YRW801-based sound set.

Risks/study notes: voice stealing is simple oldest-off-then-oldest-on; many controllers are ignored or only partially supported; note-on is two-phase because tone-header loading must complete before some registers are programmed.

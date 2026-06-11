# Research: sources/bpf-next/sound/isa/gus/gus_volume.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_volume.c`
- Numeric helpers for converting ALSA-style linear volume and playback frequency into GF1 hardware formats.
- Owns the actual `snd_gf1_atten_table` definition by including `gus_tables.h` with `__GUS_TABLES_ALLOC__`, and exports it for the synth module.
- `snd_gf1_lvol_to_gvol_raw()` computes GF1 exponent/mantissa volume encoding; `snd_gf1_translate_freq()` converts fixed-point playback rate against `gus->gf1.playback_freq`.
- Integration role is support math for PCM/synth volume and pitch programming.
- Risks/study notes: many older helper routines are compiled out; only the exported attenuation table and two conversion functions are live here.

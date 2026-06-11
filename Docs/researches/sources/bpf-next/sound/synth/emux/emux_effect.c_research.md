# Research: sources/bpf-next/sound/synth/emux/emux_effect.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_effect.c`
- Purpose/integration: optional raw-effect layer (`#ifdef SNDRV_EMUX_USE_RAW_EFFECT`) that maps per-channel effect overrides into soundfont voice parameters and can apply some changes in real time to active voices.
- Important symbols/deps: `parm_defs[]` defines effect type/range/offset/update semantics; `snd_emux_send_effect()` records channel effect state and patches active voices; `snd_emux_setup_effect()` applies stored effects when a new voice is created; depends on `struct soundfont_voice_parm` layout and endianness-sensitive byte/word offsets.
- Risks/study notes: there is a visible bug in `snd_emux_send_effect()` where `parm_defs[i].type` uses the voice-loop index instead of `parm_defs[type].type`, which can mis-handle updates or index past the effect definition table; because offsets are field-layout dependent, this file is one of the most fragile EMUX components to change.

# Research: sources/bpf-next/sound/synth/emux/emux_proc.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_proc.c`
- Purpose/integration: procfs observability for EMUX state, exposing ports, usage, voice counts, memory usage, and soundfont counters under a card-specific `wavetableD<device>` entry.
- Important symbols/deps: `snd_emux_proc_info_read()` formats current engine state; `snd_emux_proc_init()`/`snd_emux_proc_free()` attach and remove the entry; depends on `CONFIG_SND_PROC_FS`, `emu->register_mutex`, and `emu->sflist->presets_mutex`.
- Risks/study notes: useful for runtime inspection of allocation pressure and soundfont loading; output is intentionally summary-level and omits per-voice detail unless debug code is re-enabled.

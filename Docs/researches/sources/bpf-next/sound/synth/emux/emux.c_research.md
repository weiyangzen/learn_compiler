# Research: sources/bpf-next/sound/synth/emux/emux.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux.c`
- Purpose/integration: lifecycle and registration core for the generic EMUX wavetable engine; allocates `struct snd_emux`, bridges soundfont sample callbacks to hardware ops, then registers hwdep, sequencer, optional OSS/virmidi, and proc support.
- Important symbols/deps: `snd_emux_new()`, `snd_emux_register()`, and `snd_emux_free()` are the key API; `sf_sample_{new,free,reset}` forward into `emu->ops`; depends on soundfont infrastructure (`snd_sf_new/free`), hwdep/seq/virmidi helpers, and timer-based note release support.
- Risks/study notes: registration assumes the embedding hardware driver pre-populates `emu->hw`, `emu->max_voices`, `emu->ops`, and optionally `emu->memhdr`; error unwinding in `snd_emux_register()` is shallow, so callers must pair failed registration with `snd_emux_free()` to avoid leaks.

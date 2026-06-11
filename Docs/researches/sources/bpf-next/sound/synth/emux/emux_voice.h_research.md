# Research: sources/bpf-next/sound/synth/emux/emux_voice.h

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_voice.h`
- Purpose/integration: internal EMUX interface header that ties the multi-file implementation together and exposes optional feature hooks behind config guards.
- Important symbols/deps: declares the seq, synth, effect, NRPN, OSS, proc, and hwdep helpers; `STATE_IS_PLAYING(s)` abstracts state testing; includes `sound/emux_synth.h`, so most concrete types and state constants are defined externally.
- Risks/study notes: the header encodes feature topology (`SNDRV_EMUX_USE_RAW_EFFECT`, `CONFIG_SND_PROC_FS`) and the cross-file contract; understanding which declarations disappear under config is necessary before refactoring call sites.

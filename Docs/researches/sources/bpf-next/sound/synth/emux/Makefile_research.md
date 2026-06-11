# Research: sources/bpf-next/sound/synth/emux/Makefile

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/Makefile`
- Purpose/integration: assembles the EMUX wavetable synth module from core synth, sequencer, hwdep, soundfont, and optional proc/OSS pieces.
- Important symbols/deps: base objects are `emux.o emux_synth.o emux_seq.o emux_nrpn.o emux_effect.o emux_hwdep.o soundfont.o`; `emux_proc.o` is added under `CONFIG_SND_PROC_FS`, and `emux_oss.o` under `CONFIG_SND_SEQUENCER_OSS`; final target is `snd-emux-synth.o` behind `CONFIG_SND_SYNTH_EMUX`.
- Risks/study notes: several source files are conditionally dead depending on proc/OSS config, and `emux_effect.c` also has deeper preprocessor gating inside the file.

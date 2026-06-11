# Research: sources/bpf-next/sound/synth/Makefile

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/Makefile`
- Purpose/integration: top-level ALSA synth build glue for utility memory management and the EMUX subdirectory.
- Important symbols/deps: `snd-util-mem.o` is shared by several drivers (`EMU10K1`, `TRIDENT`, `SBAWE_SEQ`); `obj-$(CONFIG_SND_SEQUENCER) += emux/` makes the EMUX subtree sequencer-gated rather than `SND_SYNTH_EMUX`-gated at this level.
- Risks/study notes: EMUX code can only participate when the sequencer stack is present; `util_mem` is reused infrastructure, not EMUX-specific code.

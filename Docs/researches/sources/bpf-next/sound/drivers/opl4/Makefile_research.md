# Research: sources/bpf-next/sound/drivers/opl4/Makefile

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl4/Makefile`
Purpose: build rules for OPL4 FM/wavetable support.

Key symbols/config: `snd-opl4-lib-y := opl4_lib.o opl4_mixer.o`, optional `opl4_proc.o` under `CONFIG_SND_PROC_FS`, synth objects `opl4_seq.o opl4_synth.o yrw801.o`; built under `CONFIG_SND_OPL4_LIB` and `CONFIG_SND_OPL4_LIB_SEQ`.

Dependencies: Kbuild config decides whether proc-memory access and sequencer synth pieces are included.

Integration role: separates the base codec/mixer/proc support from the sequencer wavetable synth.

Risks/study notes: `yrw801.o` is part of the synth object set, so the static ROM-region database is compiled only when sequencer support is enabled.

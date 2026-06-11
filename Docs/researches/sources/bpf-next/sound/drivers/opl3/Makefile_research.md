# Research: sources/bpf-next/sound/drivers/opl3/Makefile

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/Makefile`
Purpose: build rules for the OPL3 FM support library and sequencer synth pieces.

Key symbols/config: `snd-opl3-lib-y := opl3_lib.o opl3_synth.o`; `snd-opl3-synth-y := opl3_seq.o opl3_midi.o opl3_drums.o`; optional `opl3_oss.o` gated by `CONFIG_SND_SEQUENCER_OSS`; objects exported under `CONFIG_SND_OPL3_LIB`, `CONFIG_SND_OPL4_LIB`, and `CONFIG_SND_OPL3_LIB_SEQ`.

Dependencies: Kbuild config symbols decide whether the low-level library is shared by both OPL3 and OPL4 users and whether sequencer/OSS glue is built.

Integration role: defines the split between reusable FM-chip control code and sequencer-facing synth code.

Risks/study notes: `snd-opl3-lib.o` is shared by both OPL3 and OPL4 configs, so changes in low-level FM helpers affect both driver families.

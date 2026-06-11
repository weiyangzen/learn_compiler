# Research: sources/bpf-next/sound/core/seq/Makefile

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/Makefile`
- Purpose: build composition for the ALSA sequencer core and its submodules.
- Important symbols/config: `snd-seq-y` lists core objects; `snd-seq-$(CONFIG_SND_SEQ_UMP)` adds `seq_ump_convert.o`; separate module composites exist for MIDI, dummy, OSS emulation, MIDI-event conversion, and UMP client support.
- Integration role: ties Kconfig booleans/tristates to concrete kernel modules like `snd-seq`, `snd-seq-dummy`, `snd-seq-midi`, and `snd-seq-ump-client`.
- Risks: UMP conversion is conditionally compiled into the core `snd-seq` object, so behavior differs materially across configs.
- Study notes: `obj-$(CONFIG_SND_SEQUENCER_OSS) += oss/` delegates legacy OSS sequencer support to the nested directory.

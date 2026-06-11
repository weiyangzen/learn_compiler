# Research: sources/bpf-next/sound/core/seq/oss/Makefile

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/Makefile`
- Purpose: build description for the OSS sequencer emulation module.
- Important config: `snd-seq-oss-y` aggregates init, timer, ioctl, event, RW, synth, MIDI, readq, and writeq pieces into `snd-seq-oss.o`.
- Integration role: built only under `CONFIG_SND_SEQUENCER_OSS`; this is the legacy `/dev/sequencer` and `/dev/music` bridge layered on top of ALSA sequencer.
- Risks: large object aggregation means most legacy behavior is tightly coupled inside one module rather than hidden behind smaller loadable pieces.
- Study notes: `seq_oss.c` is only the device-registration front; most behavior lives in the listed helpers.

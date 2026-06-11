# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_synth.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_synth.c`
- Purpose: manages OSS-visible synth devices and MIDI-as-synth emulation.
- Important symbols: global synth table `synth_devs[]`, pseudo-device `midi_synth_dev`, driver hooks `snd_seq_oss_synth_probe/remove`, per-open setup/cleanup/reset, info/query helpers, and raw-event/sysex converters.
- Dependencies/integration: driven by sequencer-device registration from `seq_oss.c`; uses MIDI helpers to expose MIDI ports as synths in `/dev/music` mode.
- Risks: `snd_seq_oss_synth_cleanup()` sets `rec->opened = 0` rather than decrementing, so multiple opens against the same synth record would not be reference-counted correctly. `snd_seq_oss_synth_reset()` closes MIDI using `dev` instead of `info->midi_mapped`, which is suspicious once synth indices exceed real MIDI indices.
- Study notes: `event_passing` mode controls whether note events are massaged, passed through, or converted to key-pressure semantics.

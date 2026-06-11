# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_midi.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_midi.h`
- Purpose: public declarations for OSS MIDI device discovery and data-path helpers.
- Important symbols: open/close/reset APIs, input callback, info builder, and address lookup.
- Integration role: used by init, event conversion, synth emulation, and ioctl layers.
- Risks: none beyond the shared-state assumptions inherited from `seq_oss_midi.c`.
- Study notes: header exposes both byte-stream (`midi_putc`) and port-level management APIs.

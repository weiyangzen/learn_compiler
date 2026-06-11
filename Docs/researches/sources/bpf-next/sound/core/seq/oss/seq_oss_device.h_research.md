# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_device.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_device.h`
- Purpose: central shared definitions for OSS sequencer emulation state and helper APIs.
- Important symbols: `seq_oss_devinfo` (per-open instance), `seq_oss_synthinfo`, queue/timer pointers, client/port/queue IDs, file-mode helpers, and inline wrappers `snd_seq_oss_dispatch`, `snd_seq_oss_control`, `snd_seq_oss_fill_addr`.
- Dependencies/integration: pulls together rawmidi, sequencer-kernel, proc, and OSS legacy headers; included by all OSS sequencer implementation files.
- Risks: hard-coded maxima (`SNDRV_SEQ_OSS_MAX_CLIENTS`, `_SYNTH_DEVS`, `_MIDI_DEVS`) cap legacy emulation scalability.
- Study notes: `seq_oss_devinfo` is the real session object behind `file->private_data`; most OSS helpers take it first.

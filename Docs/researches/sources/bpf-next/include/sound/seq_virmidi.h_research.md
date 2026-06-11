# Research: sources/bpf-next/include/sound/seq_virmidi.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/seq_virmidi.h`
- Purpose: virtual raw-MIDI device layer backed by sequencer routing.
- Important symbols/config: per-open `struct snd_virmidi` stores parser, pending event, substream, work item, sequencer client/port, and mode; shared `struct snd_virmidi_dev` stores card/rawmidi, mode, attached client/port, flags, file lists, and locking; modes are `SNDRV_VIRMIDI_SEQ_ATTACH` and `SNDRV_VIRMIDI_SEQ_DISPATCH`.
- Dependencies/integration/risk: combines rawmidi, sequencer event coding, workqueues, and file list management. Risk areas are concurrency and routing semantics: attach mode expects an external sequencer port, dispatch mode creates its own port, and both share mutable open-instance lists.

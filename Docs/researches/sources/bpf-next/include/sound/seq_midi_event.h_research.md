# Research: sources/bpf-next/include/sound/seq_midi_event.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/seq_midi_event.h`
- Purpose: byte-stream to `snd_seq_event` encoder/decoder state.
- Important symbols/config: `struct snd_midi_event` holds queue length, parser state, running-status flags, buffer allocation, and a spinlock; APIs allocate/free, reset encode/decode state, disable status use, encode one byte into an event, and decode one event into bytes; `MAX_MIDI_EVENT_BUF` is `256`.
- Dependencies/integration/risk: integrates raw MIDI byte I/O with sequencer event transport. Study note: running-status handling (`lastcmd`, `nostat`) is central; parser reset and lock use matter when the same parser instance crosses execution contexts.

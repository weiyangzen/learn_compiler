# Research: sources/bpf-next/sound/aoa/codecs/tas-basstreble.h

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/codecs/tas-basstreble.h`
Static lookup tables for TAS3004 bass/treble programming. It exposes range constants, `tas3004_treble_table`, a bass delta table, and inline accessors; integration role is deterministic DSP coefficient selection without runtime math. Study note: comments mention smoothing/typo corrections relative to the datasheet.

# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_readq.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_readq.h`
- Purpose: read-queue structure and API declarations for OSS input buffering.
- Important symbols: `struct seq_oss_readq`, queue operations, and explicit lock/unlock macros around the internal spinlock.
- Integration role: included by OSS event, MIDI, RW, and proc code.
- Risks: callers must obey “pick/free under lock” discipline; the API is low-level and easy to misuse.
- Study notes: `input_time` caches the last timestamp emitted to avoid duplicate timing records.

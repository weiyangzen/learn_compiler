# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_event.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_event.h`
- Purpose: defines the OSS event record ABI used throughout the emulation layer.
- Important symbols: `SHORT_EVENT_SIZE`, `LONG_EVENT_SIZE`, per-layout structs (`evrec_short`, `evrec_timer`, `evrec_extended`, etc.), `union evrec`, helpers `ev_is_long()` and `ev_length()`.
- ABI role: this is the exact byte-level contract for reading/writing legacy OSS sequencer records.
- Dependencies/integration: consumed by event parsing, queues, RW paths, and echo handling.
- Risks: union layout is inherently endian/layout sensitive; callers assume 4-byte short and 8-byte long records exactly.
- Study notes: `echo` overlays the same 8-byte storage and is reused for wait/sync encodings.

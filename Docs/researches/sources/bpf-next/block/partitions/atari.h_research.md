# Research: sources/bpf-next/block/partitions/atari.h

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/atari.h`
- Purpose: defines packed on-disk Atari rootsector and partition entry layouts used by the Atari parser.
- Important symbols: `struct partition_info`, `struct rootsector`.
- ABI/binary relevance: field order and packing are essential because parser code casts raw sector data directly to these structs.
- Dependencies: basic compiler/type headers only.
- Study notes: `rootsector` reserves boot-code space and includes both four primary entries and eight ICD extension entries, matching the parser logic in `atari.c`.

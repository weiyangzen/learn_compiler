# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc37d.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc37d.h`
- Purpose: shared ABI description for Volta/Turing/Blackwell CRC notifier memory.
- Important symbols: `CRCC37D_MAX_ENTRIES = 2047`, `CRCC37D_FLIP_THRESHOLD = MAX-30`, packed `crcc37d_notifier`/`crcc37d_entry` layouts, and declarations for shared context helpers. Integration role: used by `crcc37d.c`, `crcc57d.c`, and `crcca7d.c`. Risk/study note: structure packing and reserved fields are hardware-facing and must stay exact.

# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm_types.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm_types.h`
- Purpose: defines the persistent WOPCM layout data structure.
- Important symbols: `struct xe_wopcm` with total `size` and nested `guc.base`/`guc.size`.
- Dependencies: only `linux/types.h`.
- Integration role: shared state embedded in GT/uC structures and filled by `xe_wopcm_init()`.
- Risks: only tracks the GuC region explicitly; HuC placement is implicit in layout math, not stored here.
- Study notes: comments make the offsets/base semantics explicit: `guc.base` is relative to WOPCM base.

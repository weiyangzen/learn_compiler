# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base917c.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base917c.c`
- Purpose: defines the base window format table for class `917c` and exposes `base917c_new()`, a thin constructor wrapper over `base507c_new_()`.
- Key details: `base917c_format[]` lists supported DRM pixel formats, including 8-bit indexed, 16/32-bit RGB, 10-bit, and FP16 variants; `interlock_data` is `0x00000002 << (head * 4)`. Integration depends on `base.h`/`atom.h` and the shared `base907c` function table. Risk/study note: this file is policy-only; correctness hinges on the format list and head-specific interlock bit layout.

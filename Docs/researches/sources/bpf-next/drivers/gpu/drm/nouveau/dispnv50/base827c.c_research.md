# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base827c.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base827c.c`
- Purpose: `827c`-class base window variant that mostly reuses `507c` behavior but overrides image programming for the newer class layout.
- Important symbols/configuration: `base827c_image_set()`, `base827c` function table, `base827c_new()`.
- Dependencies/integration: Reuses almost all shared helpers from `base507c.c`; only `image_set` changes to emit NV827C methods (`SET_CONTEXT_DMAS_ISO`, dual offsets, storage layout).
- Risks: Same command-stream fragility as `507c`; reuse means bugs in shared helper paths affect this class too.
- Study notes: Best read as a delta against `base507c.c`, not as a standalone design.

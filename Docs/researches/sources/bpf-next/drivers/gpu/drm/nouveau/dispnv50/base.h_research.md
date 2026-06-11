# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base.h`
- Purpose: Declarations for NV50 base window constructors and shared helper functions.
- Important symbols/configuration: Constructors `base507c_new_`, `base507c_new`, `base827c_new`, `base907c_new`, `base917c_new`; shared ops like `base507c_acquire/release/sema_set/xlut_set`, and exported `base507c_format[]`, `base907c`.
- Dependencies/integration: Pulled by generation-specific base window implementations and generic `base.c`.
- Risks: Minimal by itself; the important part is that it exposes shared helpers across class variants, so signature drift would ripple broadly.
- Study notes: Use this as the map of what functionality is reused versus specialized across base window classes.

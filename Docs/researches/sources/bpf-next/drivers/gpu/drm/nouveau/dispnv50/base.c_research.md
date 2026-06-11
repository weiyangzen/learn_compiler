# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base.c`
- Purpose: Runtime class selection for the NV50 primary/base window channel implementation.
- Important symbols/configuration: `nv50_base_new()` and its `bases[]` dispatch table mapping supported display DMA classes to constructor functions (`base507c_new`, `base827c_new`, `base907c_new`, `base917c_new`).
- Dependencies/integration: Queries display object support via `nvif_mclass()` and then instantiates the appropriate generation-specific base window object.
- Risks: Capability probing is order-sensitive; unsupported class tables cause a hard failure for primary plane setup.
- Study notes: This is the generational dispatch point; the actual programming differences live in the per-class `base*` files.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/head.h

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/head.h`
Purpose: head object/state definitions, function table, and exported generation-specific head helpers. Important symbols: `struct nvkm_head`, embedded `nvkm_head_state`, `struct nvkm_head_func`, plus `nv50_*`, `gf119_*`, `gv100_*` declarations. Dependencies/integration: consumed by `base.c`, per-generation backends, and vblank handling. Risks/study notes: `arm` vs `asy` state duplication is central to atomic-style programming; note that OR depth ownership shifts after GF119.

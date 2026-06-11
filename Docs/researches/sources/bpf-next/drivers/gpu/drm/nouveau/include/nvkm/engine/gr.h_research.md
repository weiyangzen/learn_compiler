# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/gr.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/gr.h`
Graphics engine base plus exported zcull metadata. `struct nvkm_gr` embeds `nvkm_engine` and optional `nvkm_gr_zcull_info`; helpers expose unit masks, TLB flush, ctxsw pause/resume, and instance lookup. This is user-ABI relevant because zcull info is later surfaced by `nouveau_abi16.c`. Risk areas are generation-specific constructor sprawl and the fact that `has_zcull_info` gates availability.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.c`
- Purpose: generic RM-backed GR engine wrapper around version-specific `r535_gr` logic.
- Important symbols: `nvkm_rm_gr_obj_ctor()` turns GR object creation into RM engine-object allocation tied to a channel; `nvkm_rm_gr_init()`/`fini()` invoke optional scrubber hooks from `rm->api->gr`; `nvkm_rm_gr_new()` builds the GR engine and class list from `gpu->gr`.
- Dependencies/integration: depends on `r535_gr_*` helpers and the RM API layout.
- Risks/study notes: scrubber hooks are optional; error recovery after partial construction is minimal.

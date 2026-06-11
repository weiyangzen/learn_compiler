# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uhead.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uhead.c`
Userspace head object supporting vblank events and the `SCANOUTPOS` method. `nvkm_uhead_mthd_scanoutpos()` snapshots timing state via `head->func->state()`, rejects unsupported pre-NV50 cases by returning `-ENOTSUPP`, and timestamps scanout position reads around `rgpos()`. Dependencies are head internals, core events, and NVIF head interfaces. Integration role is narrow: expose DRM-relevant scanout/vblank data safely. Study note: this is a clean example of how NVIF methods bridge directly to internal function tables.

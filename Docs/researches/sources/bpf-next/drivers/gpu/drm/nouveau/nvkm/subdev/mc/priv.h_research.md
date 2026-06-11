# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/priv.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/priv.h`
Purpose/role: private MC interface declaring backend tables, device hooks, and interrupt helpers. Important symbols: `struct nvkm_mc_map`, `struct nvkm_mc_func`, exported base/generation helpers and tables. Dependencies: public `subdev/mc.h`. Risks/study notes: shows the MC backend contract clearly: init, interrupt controller, reset table, device enable hooks, optional `unk260`.

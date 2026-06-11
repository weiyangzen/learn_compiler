# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/oproxy.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/oproxy.h`
Proxy-object wrapper API. `struct nvkm_oproxy` embeds a base object and points at a backing object; `nvkm_oproxy_func` exposes dual-phase dtor/init/fini arrays, implying mode-dependent behavior. Integration role is object indirection without duplicating full implementations. Risk is lifecycle ordering between proxy and underlying object.

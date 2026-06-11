# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/priv.h

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/priv.h`
Tiny private header exposing `nvkm_falcon_enable()` as a null-safe wrapper over `falcon->func->enable`. It is used to keep backend code compact.

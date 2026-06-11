# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/Kbuild

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/Kbuild`
Build manifest for FIFO support, showing the large split between common scheduling/channel/runlist infrastructure and per-generation backends from NV04 through GB202. It is useful for mapping architectural eras: older chips have monolithic FIFO backends, newer ones add runlist/runqueue abstractions and user object files. No runtime logic.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/disp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/disp.h`
Large display-engine object definition. `struct nvkm_disp` embeds `nvkm_engine`, RM/GSP-side objects/events, connector/head/IOR/output lists, hotplug/vblank/user events, resource masks, RAMHT/instance objects, and channel arrays. Dependencies span engine/object/event/GSP, so this is a major integration node between display hardware, RM/GSP control, and userspace-visible channels. Risks are state complexity, parallel event sources, and per-generation constructor divergence.

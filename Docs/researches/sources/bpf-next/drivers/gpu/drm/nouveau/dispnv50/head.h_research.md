# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head.h`
- Purpose: head/CRTC interface definitions and declarations for all generation-specific head backends.
- Key details: `struct nv50_head` embeds `nouveau_crtc`, CRC runtime state, OLUT storage, and optional MST encoder; `struct nv50_head_func` defines the per-generation head programming API, including view/mode/LUT/core/cursor/base/ovly/or/display_id/static window mapping. Integration role: shared contract between generic head logic and hardware-specific register emitters. Study note: backend differences are concentrated here and in `core_func.head`.

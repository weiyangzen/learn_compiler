# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chid.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chid.c`
Implements the generic channel-ID allocator and its event container. `nvkm_chid_get()`/`put()` manage a bitmap and `data[]` pointer array under lock, while `nvkm_chid_new()` pre-reserves ID ranges and initializes an event object. Dependencies are only core event and allocation primitives. Risk is low but correctness-critical because many fast-path interrupt lookups depend on `chid->data[id]` being coherent with the bitmap.

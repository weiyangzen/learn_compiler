# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/client.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/client.h`
Declares `nvif_client`, the top-level NVIF object wrapper containing an `nvif_object` and selected driver backend, plus ctor/dtor/suspend/resume entry points. It depends on `nvif/object.h`, integrates as the root parent for all later NVIF objects, and risks are lifecycle/ownership bugs because nearly every object hangs off the client.

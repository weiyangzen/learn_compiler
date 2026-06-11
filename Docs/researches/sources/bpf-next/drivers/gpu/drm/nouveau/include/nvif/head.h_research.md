# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/head.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/head.h`
Defines `nvif_head`, the display head wrapper with ctor/dtor, ID accessor, and vblank event construction. It depends on `object.h` and `event.h`, mapping the `if0013` ABI into an object; risk is low, mostly around object-handle versus logical head index semantics.

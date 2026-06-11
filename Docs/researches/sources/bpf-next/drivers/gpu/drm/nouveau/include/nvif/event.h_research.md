# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/event.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/event.h`
Provides generic event object support: callback type, `nvif_event` struct, constructed check, ctor/dtor, and allow/block controls. It depends on `object.h` and the wire ABI in `if000e.h`, integrates as the common notification mechanism for connectors, heads, channels, etc., and risks include wait-vs-async semantics and callback lifetime.

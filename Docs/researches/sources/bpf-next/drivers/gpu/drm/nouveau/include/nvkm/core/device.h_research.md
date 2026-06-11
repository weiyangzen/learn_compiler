# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/device.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/device.h`
Central device object and device-level helpers. `struct nvkm_device` aggregates hardware identity, subdevice/engine layout generated from `layout.h`, BAR/I/O access base, interrupt lists, and function tables for platform-specific lifecycle/resource access. It depends on `oclass`, suspend, interrupts, and many generated layout entries; integration role is the top-level container every subdevice/engine hangs off. Risks are large shared mutable state, macro-generated structure shape, and direct register accessor misuse via `nvkm_rd/wr/mask`.

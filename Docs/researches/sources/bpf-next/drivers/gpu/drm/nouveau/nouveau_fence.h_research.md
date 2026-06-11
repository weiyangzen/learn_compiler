# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_fence.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_fence.h`
Public fence definitions for Nouveau. It declares `struct nouveau_fence`, per-channel state `struct nouveau_fence_chan`, backend-vtable `struct nouveau_fence_priv`, common APIs, and prototypes for hardware-generation-specific fence constructors.

Dependencies are `dma-fence` and NVIF events. Integration role: it is the interface boundary between generic fence consumers and chipset-specific emit/read/sync implementations such as `nv10_fence_*`, `nv17_fence_*`, `nv50_fence_create()`, `gv100_fence_create()`.

Study note: `nouveau_fence(drm)` is a cast macro over `drm->fence`, so callers assume a backend has initialized that opaque storage correctly.

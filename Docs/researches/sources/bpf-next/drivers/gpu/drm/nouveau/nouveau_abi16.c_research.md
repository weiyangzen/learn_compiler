# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_abi16.c

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_abi16.c`
Compatibility implementation for the old ABI16 DRM userspace API. It lazily creates per-file `nouveau_abi16` state, tracks channels and NVIF-created objects, exposes old ioctls for params/zcull/channel/grobj/notifier allocation/free, and bridges a restricted `DRM_NOUVEAU_NVIF` path through `nouveau_abi16_ioctl_*` helpers. Dependencies are broad: NVIF classes/ioctls, GEM/VMM/channel/scheduler code, NVKM MM allocator, and DRM file locking; integration role is preserving legacy userspace while constraining it to device and engine-object use. Main risks are legacy ABI quirks and object/channel lifetime management under `cli->mutex`; notable compatibility hacks include engine-class remapping, CE workarounds on Volta/Turing, and intentional UVMM disabling when ABI16 is used.

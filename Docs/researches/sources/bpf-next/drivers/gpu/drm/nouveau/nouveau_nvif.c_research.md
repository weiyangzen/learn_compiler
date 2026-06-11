# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_nvif.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_nvif.c`
Defines the NVIF driver backend that talks directly to linked-in NVKM rather than an external transport. It provides map/unmap/ioctl/suspend/resume callbacks and packages them into `nvif_driver_nvkm`.

Dependencies are core NVKM client/ioctl/object routines plus NVIF abstractions. Integration role is foundational but compact: this is the transport layer used by `nvif_driver_init()` in the DRM bring-up path, allowing higher-level NVIF objects to operate against in-kernel NVKM.

Study note: event delivery converts NVKM event results back from `nvif_event->func`, so this file is the bridge for async notifications as well as control calls.

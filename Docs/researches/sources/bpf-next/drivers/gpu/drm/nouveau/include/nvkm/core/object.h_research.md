# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/object.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/object.h`
Base object model for NVKM. `struct nvkm_object` holds class/handle/client/engine identity plus tree/rbtree links; `nvkm_object_func` defines lifecycle, methods, notification, map/unmap, bind, class enumeration, and uevent hooks. This is the main internal object-dispatch substrate beneath NVIF/ioctl allocations. Risk centers on consistent insertion/removal in the client tree and correct class-specific method routing.

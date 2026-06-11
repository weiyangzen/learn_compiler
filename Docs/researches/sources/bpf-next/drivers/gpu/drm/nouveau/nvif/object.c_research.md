# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/object.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/object.c`
Purpose: core NVIF transport for object creation, ioctl dispatch, method calls, map/unmap, and class enumeration. Important symbols: `nvif_object_ctor/dtor/ioctl/mthd/map/unmap`, `nvif_object_sclass_get`, `nvif_object_map_handle`. Dependencies/integration: every higher NVIF wrapper funnels through this file to talk to the backend driver. Risks/study notes: object handle injection into ioctl headers is central ABI behavior; map path supports both direct IO mappings and driver-managed VA mappings.

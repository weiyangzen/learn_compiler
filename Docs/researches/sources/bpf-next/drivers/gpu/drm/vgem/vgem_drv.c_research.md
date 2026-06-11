# Research: sources/bpf-next/drivers/gpu/drm/vgem/vgem_drv.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/vgem/vgem_drv.c`
- Purpose: implements the top-level vgem DRM device, file open/close handling, GEM object creation, fence ioctls, and module init/exit.
- Important symbols: singleton `vgem_device`, `vgem_open()/vgem_postclose()`, `vgem_ioctls[]`, `vgem_gem_create_object()`, `vgem_driver`, and module init/exit using `faux_device`.
- Dependencies/integration: uses `drm_gem_shmem_helper`; object creation forces `map_wc = true` because the driver lacks explicit CPU access ioctls and wants dma-buf sharing to remain coherent.
- Risks/study notes: module lifetime is singleton/global. Error unwinding is handled with devres groups on a synthetic device, so this is more like an infrastructure service than a normal bus-bound driver.

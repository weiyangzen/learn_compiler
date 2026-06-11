# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_ioctl.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_ioctl.c`
- Implements QXL-specific DRM ioctls for buffer allocation/mapping, execbuffer submission, surface updates, capability queries, and surface allocation.
- Important symbols: `qxl_alloc_ioctl()`, `qxl_map_ioctl()`, `qxl_execbuffer_ioctl()`, `qxl_update_area_ioctl()`, `qxl_getparam_ioctl()`, `qxl_clientcap_ioctl()`, `qxl_alloc_surf_ioctl()`.
- Dependencies: UAPI structs from `drm/qxl_drm.h`, BO lookup/reservation, relocation patching helpers, release submission path, and QXL ROM fields.
- Integration role: userspace command ingress, especially `execbuffer`, which copies commands into release BOs and applies relocations to physical addresses or surface IDs.
- Risks/study notes: execbuffer only accepts draw commands here; command payloads must exclude the leading `qxl_release_info`; several failure paths collapse underlying errors to `-ENOMEM`, which can obscure diagnosis.

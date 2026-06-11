# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_drv.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_drv.c`
- Purpose: top-level DRM driver, IOCTL layer, per-file open/close, mmap routing, fdinfo/debugfs hooks, and platform driver/module entry.
- Important symbols: user-object compatibility helpers (`panthor_set_uobj`, `panthor_get_uobj_array`, `PANTHOR_UOBJ_*` macros); submission machinery (`struct panthor_submit_ctx`, syncobj signal/wait tracking, dependency wiring, batched job push); many IOCTL handlers for device queries, VM/BO/group/heap operations, BO label/sync/info, and MMIO-offset control; `panthor_mmap()` remaps user-chosen MMIO offsets to the kernel canonical region.
- Dependencies/integration: bridges uAPI structs from `drm/panthor_drm.h` into job, VM, GEM, heap, MMU, and devfreq subsystems; platform probe delegates to `panthor_device_init()`.
- Risks/study notes: backward/forward uAPI compatibility is explicit through minimum-size logic and per-element `copy_struct_from_user`; submission ordering depends on reservation locking before arming/pushing jobs; privileged group priorities require `CAP_SYS_NICE` or DRM master; ioctl flag validation is scattered and worth auditing for consistency.

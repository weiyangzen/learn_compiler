# Research: sources/bpf-next/drivers/accel/rocket/rocket_device.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_device.c`
- Purpose: initializes and tears down the facade DRM device that represents all Rocket cores together.
- Important symbols/configuration: `rocket_device_init()` counts available `rockchip,rk3588-rknn-core` nodes, allocates `rdev->cores`, sets DMA limits, initializes `sched_lock`, and registers the DRM device.
- Dependencies: platform/OF discovery, DRM core, DMA API, and device-managed allocation.
- Integration role: shared container for multi-core scheduling exposed to userspace as one DRM device.
- Risks: global core count is derived from the DT globally rather than from children of a specific parent; `rocket_device_fini()` expects `num_cores == 0`.

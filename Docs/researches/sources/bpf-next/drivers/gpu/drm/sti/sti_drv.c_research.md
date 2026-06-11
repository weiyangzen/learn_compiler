# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_drv.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_drv.c`
Top-level DRM driver and component master. It defines debugfs FPS controls (`fps_get`, writable `fps_show`), mode config limits (`4096x4096`), DRM driver ops (`DRIVER_MODESET | DRIVER_GEM | DRIVER_ATOMIC`, DMA GEM/fbdev helpers), and bind/unbind lifecycle. `sti_bind()` allocates the DRM device, initializes private state, binds all subcomponents, registers the device, resets mode config, and starts a generic DRM client. `sti_platform_probe()` sets a 32-bit coherent DMA mask, populates child OF devices, then runs `drm_of_component_probe()`. Dependencies: component framework, DRM DMA helpers, OF probing, all subdrivers in the `drivers[]` registration array. Risks/study notes: `dev_private` ownership is manual; cleanup order matters because subcomponents dereference `sti_private->compo`.

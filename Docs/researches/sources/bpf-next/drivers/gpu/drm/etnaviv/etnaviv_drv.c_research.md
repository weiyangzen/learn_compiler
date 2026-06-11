# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_drv.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_drv.c`
- Purpose: top-level DRM/platform driver for etnaviv, including probe/bind, file open/close, debugfs, and ioctl dispatch.
- Important symbols/configuration: file hooks `etnaviv_open()`/`etnaviv_postclose()`, ioctl table `etnaviv_ioctls[]`, DRM driver descriptor `etnaviv_drm_driver`, component master ops `etnaviv_bind()`/`unbind()`, platform probe/remove, module init/exit.
- Dependencies: DRM core, GEM, PRIME, scheduler, OF/component framework, etnaviv GPU/MMU/GEM/perfmon subsystems.
- Integration role: ties per-GPU component devices into one DRM render driver, allocates shared private state, and exposes userspace ioctls.
- Risks: `etnaviv_open()` allocates an xarray context ID before MMU context init, but on MMU init failure it jumps to `out_free` without erasing the allocated xarray entry. That looks like a resource leak in the visible code. DMA mask assumptions are also critical because command buffers and page tables must stay addressable by hardware.
- Study notes: debugfs helpers are a good runtime map of internals (`gpu`, `gem`, `mm`, `mmu`, `ring`); module init calls `etnaviv_validate_init()` before registering drivers.

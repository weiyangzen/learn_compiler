# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_drv.h

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_drv.h`
- Purpose: Driver-wide private declarations and legacy/KMS interface version constants.
- Important symbols/configuration: Driver identity macros `DRIVER_NAME`, `DRIVER_DESC`, `DRIVER_AUTHOR`; legacy interface version `DRIVER_MAJOR/MINOR/PATCHLEVEL`; prototypes for KMS load/open/postclose and `radeon_drm_ioctl()`; ATPX handler declarations with `CONFIG_VGA_SWITCHEROO` stubs.
- Dependencies: Includes `radeon_family.h`, firmware/platform headers, and relies on external implementations in `radeon_drv.c` and other files.
- Integration role: Common header for driver registration and ATPX/switcheroo cross-file coordination.
- Risks: The long historical comment block is documentation, but it signals real ABI stability expectations. Conditional ATPX stubs mean callers can compile regardless of switcheroo support.
- Study notes: This header is mostly interface surface; the real operational logic is in `radeon_drv.c` and `radeon_device.c`.

# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_plane.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_plane.c`
- Purpose: implements SH Mobile DRM primary/overlay plane support on top of DRM atomic helpers, including framebuffer DMA address calculation and LCDC register programming.
- Important symbols: `struct shmob_drm_plane`, `struct shmob_drm_plane_state`, `shmob_drm_plane_compute_base()`, `shmob_drm_plane_atomic_check()`, `shmob_drm_primary_plane_setup()`, `shmob_drm_overlay_plane_setup()`, `shmob_drm_plane_create()`.
- Format handling is split through `shmob_drm_format_info()` and `shmob_drm_format_is_yuv()`. The visible formats list is fixed in `formats[]` and includes RGB plus several NVxx YUV layouts.
- Integration role: bridges DRM plane state into SH Mobile LCDC register writes via `lcdc_write()` / `lcdc_write_mirror()`. Primary planes update `LDDFR/LDSA*R/LDMLSR/LDRCNTR`; overlays update `LDB*` bank registers and per-plane alpha/layer settings.
- Dependencies: DRM atomic core, DMA GEM framebuffer helpers, local format metadata from the SH Mobile DRM driver, and register helpers from `shmob_drm_regs.h`.
- Risks: no scaling support (`DRM_PLANE_NO_SCALING` both ways), YUV colorspace is hardcoded to REC709, overlay disable path only handles overlay planes, and DMA addresses are stored in `u32`, reflecting hardware/address-width assumptions.
- Study notes: base-address computation for planar YUV is the key hardware-specific logic; also note the manual `visible = false` fix when `crtc` is absent because DRM core does not reset that field automatically.

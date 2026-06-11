# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos7_drm_decon.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos7_drm_decon.c`
Purpose: Exynos7/7870 DECON driver for a smaller two-window controller. It performs mode timing setup, window shadow-protection, vblank waiting, plane programming, runtime PM clock management, and optional DPI encoder hookup.
Important symbols/config: `struct decon_data` abstracts SoC register layout shifts, `struct decon_context`, `WINDOWS_NR`, `decon_shadow_protect_win`, `decon_wait_for_vblank`, `decon_commit`, `decon_enable/disable_vblank`, `decon_update_plane`, `decon_init`, and DT match data for `samsung,exynos7-decon` / `samsung,exynos7870-decon`. Dependencies are Exynos DRM plane/CRTC/DMA APIs, register macros from `regs-decon7.h`, clock APIs, and optionally `exynos_dpi_probe/bind/remove`.
Integration role: another Exynos CRTC backend selected by DT/Kconfig, with different window counts and register layout than the 5433 implementation. Risks/study notes: shadow-protection sequencing is central because updates latch at vsync; `decon_clear_channels()` waits for vblank to finish disable, which can timeout; burst-length fallback again encodes a hardware-specific tearing/IOMMU workaround.

# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos5433_drm_decon.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos5433_drm_decon.c`
Purpose: Exynos5433 DECON CRTC/display controller driver. It manages plane/window programming, timing/triggers, vblank/TE IRQs, runtime PM, per-output-mode differences (LCD vs HDMI, RGB vs I80), and component binding into Exynos DRM.
Important symbols/config: `struct decon_context`, window constants `WINDOWS_NR`, `PRIMARY_WIN`, `CURSON_WIN`, output flags `I80_HW_TRG`/`IFTYPE_HDMI`, helpers like `decon_commit`, `decon_update_plane`, `decon_atomic_enable/disable`, `decon_get_frame_count`, `decon_swreset`, IRQ handlers, runtime PM ops, and DT matches `samsung,exynos5433-decon` / `...-tv`. Dependencies are Exynos DRM plane/CRTC/DMA helpers, clock/regmap/syscon infrastructure, and register definitions from `regs-decon5433.h`.
Integration role: supplies one Exynos CRTC implementation, allocates multiple planes, registers DMA/IOMMU participation, and emits vblank events into DRM core. Risks/study notes: frame-count logic is timing-sensitive and compensates differently for I80 vs RGB/interlaced paths; burst-length reduction for narrow buffers is a hardware stability workaround; IRQ availability determines whether a mode is valid.

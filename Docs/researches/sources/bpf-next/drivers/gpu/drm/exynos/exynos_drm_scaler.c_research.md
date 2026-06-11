# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_scaler.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_scaler.c`
- Purpose: Exynos IPP scaler/converter driver supporting crop, scale, rotate, and color conversion.
- Important symbols/config: `scaler_context`, `scaler_data`, and `scaler_format` describe clocks, MMIO, task state, and DRM-to-hardware format mapping; `scaler_commit()` resets hardware, programs source/destination geometry, ratios, rotation, CSC, timeout, and starts the engine.
- Dependencies/integration: component driver registered into the Exynos IPP framework with capabilities `CROP|ROTATE|SCALE|CONVERT`; uses runtime PM, threaded IRQ, up to 4 clocks, and `regs-scaler.h` macros; SoC match data selects clock names and exposed format/limit tables.
- Format/config details: `scaler_formats[]` covers planar/semi-planar YUV plus several RGB layouts; `exynos5420_formats[]` adds advertised per-format IPP limits and Samsung tiled-modifier support for selected formats.
- Risks/study notes: `scaler_commit()` returns immediately on reset failure after `pm_runtime_resume_and_get()`, so the runtime PM reference appears to leak on that error path; like rotator, only one `task` can be in flight; tiled handling is reduced to `modifier != 0`, so correctness depends on IPP framework validation.

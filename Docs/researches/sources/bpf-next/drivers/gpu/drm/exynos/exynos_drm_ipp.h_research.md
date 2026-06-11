# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_ipp.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_ipp.h`
- Shared IPP header defining the backend callback ABI, central `struct exynos_drm_ipp`, task/buffer representations, supported-format descriptors, helper macros for size/scale limit tables, and compile-time stubs when `CONFIG_DRM_EXYNOS_IPP` is disabled.
- Important symbols are `struct exynos_drm_ipp_funcs`, `struct exynos_drm_ipp_task`, `struct exynos_drm_ipp_buffer`, `struct exynos_drm_ipp_formats`, and macros like `IPP_SIZE_LIMIT()` / `IPP_SCALE_LIMIT()`.
- Study notes: read this as the contract between `exynos_drm_ipp.c` and hardware backends; comments describe expected async completion semantics, including the requirement that backends call `exynos_drm_ipp_task_done()`.

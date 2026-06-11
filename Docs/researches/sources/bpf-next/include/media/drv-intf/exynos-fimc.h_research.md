# Research: sources/bpf-next/include/media/drv-intf/exynos-fimc.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/drv-intf/exynos-fimc.h`
Purpose: Exynos/S5P camera interface integration header for pipeline wiring, bus selection, source descriptors, formats, and media-pipeline callbacks. Important symbols: `enum fimc_input`, `enum fimc_bus_type`, group IDs, `struct fimc_source_info`, `struct fimc_fmt`, `struct exynos_media_pipeline_ops`, and `fimc_pipeline_call`. Dependencies: media-controller, V4L2, and Exynos-specific pipeline objects. Risks/study notes: format flags mix memory layout, compression, and usage-mode semantics in one field; `fimc_pipeline_call` folds missing-pipeline vs missing-op errors into different errno values, which drivers may depend on.

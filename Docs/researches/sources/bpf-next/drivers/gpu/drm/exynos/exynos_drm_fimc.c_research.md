# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fimc.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fimc.c`
- FIMC IPP backend: programs Samsung FIMC hardware for crop/scale/rotate/format-convert/writeback tasks, registers itself as an Exynos IPP engine, and manages clocks/IRQs/runtime PM around one-shot jobs.
- Important pieces are `struct fimc_context`, `struct fimc_scaler`, the register programming helpers, `fimc_commit()`/`fimc_abort()`, `fimc_irq_handler()`, `fimc_formats[]` plus per-generation limit tables, and the `fimc_mask` module parameter that decides which aliases belong to DRM instead of V4L2.
- Risks/study notes: `fimc_commit()` calls `fimc_set_prescaler()` but ignores its return value; `fimc_bind()` calls `exynos_drm_register_dma()` without checking failure; study flow as `IPP commit -> register programming -> IRQ -> exynos_drm_ipp_task_done()`.

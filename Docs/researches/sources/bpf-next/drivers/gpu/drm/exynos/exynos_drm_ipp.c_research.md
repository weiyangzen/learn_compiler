# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_ipp.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_ipp.c`
- Core IPP framework shared by FIMC/GSC and similar engines: registers IPP devices, enumerates capabilities/formats/limits through IOCTLs, validates task parameters, pins GEM buffers, schedules tasks, manages blocking/nonblocking completion, and emits completion events.
- Key symbols are `exynos_drm_ipp_register()`, `exynos_drm_ipp_get_*_ioctl()`, `exynos_drm_ipp_commit_ioctl()`, `struct exynos_drm_ipp_task`, the parameter map table `exynos_drm_ipp_params_maps[]`, and the scheduling/completion helpers `exynos_drm_ipp_schedule_task()` and `exynos_drm_ipp_task_done()`.
- Risks/study notes: `num_ipp` is incremented on register but never decremented on unregister, so `exynos_drm_ipp_get_res_ioctl()` can report a stale `count_ipps`; `exynos_drm_ipp_task_setup_buffers()` does not release already-pinned source GEMs if destination setup fails; this file is the semantic center for IPP limits, async cleanup, and event delivery.

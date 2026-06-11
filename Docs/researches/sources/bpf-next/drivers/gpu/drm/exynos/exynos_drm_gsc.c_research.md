# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gsc.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gsc.c`
- GSC IPP backend: configures Samsung general-scaler hardware for crop/scale/rotate/format-convert tasks, using large built-in filter coefficient tables and per-SoC size/scale limits exposed through the IPP framework.
- Important pieces are `struct gsc_context`, `struct gsc_scaler`, `struct gsc_driverdata`, the `h_coef_8t`/`v_coef_4t` tables, `gsc_commit()`/`gsc_abort()`, and the `gsc_exynos*_drvdata` match entries that define clocks and limits.
- Risks/study notes: `gsc_commit()` ignores the return value from `gsc_set_prescaler()` and still starts hardware; runtime behavior is strongly tied to format-limit tables and rotation-aware size checks, so study it with `exynos_drm_ipp.c` rather than in isolation.

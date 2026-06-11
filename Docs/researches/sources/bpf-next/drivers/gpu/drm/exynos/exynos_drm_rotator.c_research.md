# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_rotator.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_rotator.c`
- Purpose: Exynos IPP rotator driver that programs a dedicated rotator block for crop + rotation + DMA read/write operations.
- Important symbols/config: `rot_context` holds MMIO base, clock, current `task`, and advertised format table; `rotator_commit()` is the IPP entrypoint; `rotator_irq_handler()` completes exactly one in-flight `exynos_drm_ipp_task`; SoC-specific `rotator_*_formats` and `drm_exynos_ipp_limit` tables define supported formats and geometry limits.
- Dependencies/integration: binds as a component, registers with Exynos IPP via `exynos_drm_ipp_register()`, registers DMA with `exynos_drm_register_dma()`, uses runtime PM and a single `"rotator"` clock, and relies on `regs-rotator.h` bitfields.
- Hardware programming: source format only distinguishes `NV12` and `XRGB8888`; buffer setup writes size/crop/address registers; destination transform encodes DRM rotation/reflection flags.
- Risks/study notes: only one task pointer exists, so concurrency/queueing is external; unsupported IRQ status maps to `-EINVAL`; no obvious guard against committing a second task before IRQ completion; limit tables are advertised to IPP but not revalidated locally in `commit()`.

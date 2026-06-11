# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gem.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_gem.h`
- Internal GEM header defining `struct exynos_drm_gem`, the `to_exynos_gem()` cast helper, and the API surface used by framebuffer, G2D, and IPP code.
- Important fields are `flags`, `size`, `cookie`, `kvaddr`, `dma_addr`, `dma_attrs`, and optional imported `sgt`; these encode the memory-allocation and DMA-mapping state shared across the driver.
- Study notes: this file is the memory-object contract for the subset; the runtime semantics are implemented in `exynos_drm_gem.c`.

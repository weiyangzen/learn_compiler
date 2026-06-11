# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpummu.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_gpummu.c`
- **Purpose:** Implements the legacy A2xx GPU MMU as a software-managed page table backed by DMA-coherent memory.
- **Important symbols/config:** Fixed VA layout via `GPUMMU_VA_START`, `GPUMMU_VA_RANGE`, `GPUMMU_PAGE_SIZE`, `TABLE_SIZE`; `a2xx_gpummu_map()` writes PTEs with simple read/write permission bits; `a2xx_gpummu_params()` exposes table base and translation-error slot to HW init.
- **Dependencies/integration:** Uses `msm_mmu` ops, Linux DMA APIs, scatterlist page iteration, and direct register invalidation through `REG_A2XX_MH_MMU_INVALIDATE`; created from `a2xx_create_vm()` in `a2xx_gpu.c`.
- **Risks/study notes:** Mapping logic ignores `len` during population and walks the whole DMA sg page iterator; `off != 0` only triggers `WARN_ON`, not enforcement; no explicit bounds checks against the fixed VA aperture; every map/unmap immediately invalidates the entire MMU/TC, so batching/perf is limited.

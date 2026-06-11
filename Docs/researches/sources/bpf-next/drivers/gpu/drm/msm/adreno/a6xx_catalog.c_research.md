# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_catalog.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_catalog.c`
- **Purpose:** Large data catalog for Adreno 6xx/7xx/8xx families: chip identification, firmware/zap selection, quirks, speed bins, GMEM sizing, secure register protection tables, GBIF/HWCG register lists, and power-up/IFPC/non-context restore lists.
- **Important symbols/config:** `a6xx_gpus[]`, `a7xx_gpus[]`, and `a8xx_gpus[]` are the top-level probe catalogs; `a6xx_info` payloads attach `hwcg`, `protect`, `gbif_cx`, `gmu_cgc_mode`, `prim_fifo_threshold`, BCM bandwidth metadata, and optional reglists for power-up/IFPC; `DECLARE_ADRENO_PROTECT(...)`, `DECLARE_ADRENO_GPULIST(...)`, and reglist macros turn static tables into typed descriptors.
- **Dependencies/integration:** Consumed by core adreno probe and family-specific GPU/GMU wrappers; depends on XML register headers, chip-ID/speedbin macros, and function tables like `a6xx_gpu_funcs`, `a7xx_gpu_funcs`, `a8xx_gpu_funcs`, `a6xx_gmuwrapper_funcs`.
- **Risks/study notes:** Matching is order-sensitive and sometimes disambiguated by `.machine` or `.revn`; many chips reuse firmware names but differ in quirks and restore tables; register protection coverage is a security/stability boundary, and only some tables are checked by `BUILD_BUG_ON` in `__build_asserts()`.

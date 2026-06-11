# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_catalog.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a3xx_catalog.c`
- **Purpose:** Static catalog mapping A3xx chip IDs to firmware, GMEM size, revision metadata, and function table.
- **Important symbols/config:** `a3xx_gpus[]` entries choose PM4/PFP firmware (`a300_*`, `a330_*`), `revn`, `gmem`, inactive timeout, and `a3xx_gpu_funcs`; `DECLARE_ADRENO_GPULIST(a3xx)` exports the table to core probe logic.
- **Dependencies/integration:** Consumed by common adreno enumeration code; depends on chip ID matching macros and `a3xx_gpu_funcs`.
- **Risks/study notes:** Table order and revision tagging matter when chip IDs overlap conceptually; this file is pure data, so firmware selection bugs or wrong GMEM sizing usually trace back here first.

# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_catalog.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a4xx_catalog.c`
- **Purpose:** Static catalog for A4xx device IDs, firmware selection, GMEM sizing, and dispatch into `a4xx_gpu_funcs`.
- **Important symbols/config:** `a4xx_gpus[]` covers A405/A420/A430 with shared `a420_*` firmware names, per-chip `revn`, GMEM size, and inactive timeout; `DECLARE_ADRENO_GPULIST(a4xx)` exports the list.
- **Dependencies/integration:** Used by common adreno detection/probe.
- **Risks/study notes:** Since multiple chips share firmware names, problems on one part may still trace to per-chip init logic rather than firmware mismatch.

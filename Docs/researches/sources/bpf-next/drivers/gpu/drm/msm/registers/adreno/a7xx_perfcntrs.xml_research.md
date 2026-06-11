# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a7xx_perfcntrs.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a7xx_perfcntrs.xml`
- Purpose: A7xx performance-counter selector definitions, expanding the A6xx block set and adding newer architectural features.
- Important symbols/configuration: retains A6xx-style block enums but with `A7XX_`-prefixed values and many additions: CP gains cluster fullness/cache/AQE/mesh counters; PC adds mesh and compute/gfx stall counters; HLSQ/SP add LPAC/BV/STCHE/RTU-related counters; RB adds VRS counters; new enums `a7xx_gbif_perfcounter_select` and `a7xx_ufc_perfcounter_select` appear.
- Dependencies: imports common Adreno XML and PM4 XML; otherwise self-contained.
- Integration role: acts as the selector vocabulary for profiling on A7xx, revealing new hardware units and work types exposed to tooling and driver diagnostics.
- Risks: many values are explicitly `RESERVED_*`, so contiguous ranges are not semantically dense; downstream code must not assume every integer maps to a meaningful event. Several counters are architecture-specific enough that name matching with A6xx is only partially safe.
- Study notes: this file is useful for architectural diffing. New categories like mesh, ray tracing (`RTU` in SP counters), VRS, GBIF, and UFC show where A7xx materially departs from A6xx even without seeing the programming registers.

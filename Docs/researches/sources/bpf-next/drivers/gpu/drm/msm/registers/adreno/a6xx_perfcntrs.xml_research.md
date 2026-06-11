# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_perfcntrs.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_perfcntrs.xml`
- Purpose: performance-counter selector enum source for A6xx GPU blocks.
- Important symbols/configuration: per-block selector enums include `a6xx_cp_perfcounter_select`, `a6xx_rbbm_perfcounter_select`, `a6xx_pc_perfcounter_select`, `a6xx_vfd_perfcounter_select`, `a6xx_hlsq_perfcounter_select`, `a6xx_vpc_perfcounter_select`, `a6xx_tse_perfcounter_select`, `a6xx_ras_perfcounter_select`, `a6xx_uche_perfcounter_select`, `a6xx_tp_perfcounter_select`, `a6xx_sp_perfcounter_select`, `a6xx_rb_perfcounter_select`, `a6xx_vsc_perfcounter_select`, `a6xx_ccu_perfcounter_select`, `a6xx_lrz_perfcounter_select`, and `a6xx_cmp_perfcounter_select`.
- Dependencies: imports `adreno_common.xml` and `adreno_pm4.xml`, though the visible content is purely enum declarations.
- Integration role: gives driver/profiling tooling stable symbolic names for mux values programmed into block-specific perf counter select registers.
- Risks: semantics are block-local and often fine-grained; names alone do not convey counter width, accumulation behavior, or availability on subvariants. Some names contain obvious typos from source truth (`INVISILBE`), which means generated identifiers may preserve imperfect spelling.
- Study notes: the layout is a good map of hardware pipeline structure. A7xx perf files are best compared side-by-side to spot new blocks/capabilities such as VRS, GBIF, UFC, RTU, and extra cache/latency counters.

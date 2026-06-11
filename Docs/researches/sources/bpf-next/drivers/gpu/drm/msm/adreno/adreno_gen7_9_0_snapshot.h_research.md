# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_9_0_snapshot.h

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_9_0_snapshot.h`
- Purpose: richer Gen7.9.0 snapshot manifest covering newer debug buses, external core state, CP indexed debug windows, and more detailed BR/BV/LPAC/SP/TPL1 partitions.
- Important symbols:
  - Debug bus definitions split across core/GX/CX (`gen7_9_0_debugbus_blocks`, `gen7_9_0_gbif_debugbus_blocks`, `gen7_9_0_cx_debugbus_blocks`).
  - Register manifests for GPU, GMU, GMUGX, CX misc, DBGC, CX DBGC, RSCC, CPR, DPM, leakage, ACD, GPUCC, ISENSE.
  - Fine-grained cluster and SPTP tables (`gen7_9_0_clusters`, `gen7_9_0_sptp_clusters`) and RB selector configs.
  - `gen7_9_0_cp_indexed_reg_list`: special indirect-register debug regions that must be read through address/data pairs instead of flat MMIO ranges.
- Dependencies: `a6xx_gpu_state.h` plus snapshot helper types such as `gen7_reg_list`, `gen7_cluster_registers`, `gen7_sptp_cluster_registers`, `a6xx_indexed_registers`.
- Integration role: this is the most feature-complete data source for Gen7 snapshot tooling; it captures not just base GPU/GMU state but also auxiliary power/clock/debug infrastructure.
- Risks:
  - Highest maintenance burden in this set: many near-duplicate per-pipe tables and several categories of external registers.
  - Indexed CP debug windows add another access mode; bugs there would silently corrupt crashdump fidelity.
- Study notes: the comments are useful here; they annotate block/pipeline/cluster intent. If studying snapshot architecture, this file shows the full model: flat ranges, pipe/cluster-specific ranges, selector-based sub-blocks, and indirect debug spaces.

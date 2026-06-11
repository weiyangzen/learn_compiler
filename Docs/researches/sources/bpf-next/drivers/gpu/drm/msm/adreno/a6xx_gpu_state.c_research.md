# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu_state.c

Source group: `group-001710-219a011804da`
Grouped report: `Docs/researches/groups/group-001710-219a011804da_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_gpu_state.c`
- Purpose: captures and prints detailed GPU/GMU crash state, including registers, indexed register banks, shader memories, cluster dumps, debugbus data, GMU BO contents, and HFI history.
- Important symbols:
  - State container: `struct a6xx_gpu_state`, `struct a6xx_gpu_state_obj`.
  - Allocation ownership helpers: `state_kcalloc`, `state_kmemdup`, `a6xx_gpu_state_destroy`.
  - Crashdumper interface: `a6xx_crashdumper_init`, `a6xx_crashdumper_run`, `CRASHDUMP_*` helpers.
  - Snapshot collectors: `a6xx_get_registers`, `a7xx_get_registers`, `a6xx_get_shaders`, `a6xx_get_clusters`, `a6xx_get_dbgahb_clusters`, `a6xx_get_debugbus`, `a6xx_get_gmu_registers`, `a6xx_snapshot_gmu_bo`, `a6xx_snapshot_gmu_hfi_history`.
  - Public API: `a6xx_gpu_state_get`, `a6xx_gpu_state_put`, `a6xx_show`.
- Dependencies:
  - GMU/GPU headers, ASCII85 encoding, register metadata from `a6xx_gpu_state.h`, and generated Gen7 snapshot headers.
  - Uses platform resource `cx_dbgc` for CX debug-bus access.
- Integration role:
  - Feeds DRM MSM GPU-state/debug output and is tightly coupled to recovery/devcoredump workflows.
  - Understands when to use the GPU crashdumper versus CPU-side register reads, especially when the SMMU is stalled.
- Risks:
  - Large memory snapshots and many best-effort reads; failures mostly degrade output rather than aborting.
  - Crashdumper requires working memory access and SPTPRAC/GX availability, so faulted states can produce partial snapshots.
  - Direct register pokes for debug buses and mempool stabilization can perturb hardware state if reused casually.
- Study notes:
  - `a6xx_gpu_state_get` is the orchestration entry point; it shows capture ordering and the GX-off/SMMU-stalled fallbacks.
  - Printing is YAML-like text with ASCII85 payloads, which matters if downstream tooling parses these dumps.

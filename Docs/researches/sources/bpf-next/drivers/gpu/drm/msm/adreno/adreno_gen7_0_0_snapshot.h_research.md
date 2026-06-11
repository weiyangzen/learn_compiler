# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_0_0_snapshot.h

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_0_0_snapshot.h`
- Purpose: declarative crashdump/snapshot register manifest for Gen7.0.0 GPUs and GMU.
- Important symbols:
  - `gen7_0_0_debugbus_blocks`, `gen7_0_0_shader_blocks`.
  - Large register-range arrays for GPU, GMU, GMUGX, RSCC, CPR, GPUCC, CX misc, DPM, plus pipe/cluster-specific ranges.
  - `gen7_0_0_clusters` and `gen7_0_0_sptp_clusters`: map cluster + pipe + forced-context state to register lists, with optional selector registers like `gen7_0_0_rb_rac_sel`.
  - `gen7_0_0_reg_list` and `gen7_0_0_external_core_regs`: top-level collections used by snapshot code.
- Dependencies: `a6xx_gpu_state.h` types/macros and register constants.
- Integration role: snapshot code consumes these static tables instead of hardcoding generation logic in C; this header is effectively data-driven debug tooling.
- Risks:
  - Large hardcoded ranges are easy to get subtly wrong and hard to review.
  - The dump format relies on `UINT_MAX` terminators and 8-byte alignment; the `static_assert`s protect that ABI.
- Study notes: the repeated pattern is “array of `<start, end>` register pairs,” then higher-level grouping tables that tell the snapshot walker when and where to use each array.

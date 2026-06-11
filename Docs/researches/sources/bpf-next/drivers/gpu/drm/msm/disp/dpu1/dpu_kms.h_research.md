# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.h`
- Purpose: shared KMS driver definitions, macros, and the top-level `struct dpu_kms`/global state types.
- Important symbols: logging macros `DPU_DEBUG`, `DPU_ERROR`; `struct dpu_kms` aggregates catalog, UBWC config, MMIO, RM, perf, VBIF/MDP objects, clocks, runtime PM state, and ICC paths; `struct dpu_global_state` maps hardware resources to active CRTC IDs for atomic reservation.
- Dependencies: MSM DRM/KMS/MMU headers plus many DPU block headers.
- Integration role: central header consumed across the DPU subtree for accessing KMS-wide services and global atomic resource tracking.
- Risks/study notes: `dpu_global_state` array dimensions are derived from enum ranges, so enum ordering in `dpu_hw_mdss.h` is part of the internal contract.

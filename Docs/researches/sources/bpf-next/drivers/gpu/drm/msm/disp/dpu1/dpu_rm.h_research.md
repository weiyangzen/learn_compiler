# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.h`
- Purpose: Public interface and core data structures for DPU1 resource management.
- Important symbols: `struct dpu_rm` stores arrays of discovered HW blocks and `has_legacy_ctls`; `struct dpu_rm_sspp_requirements` drives SSPP feature matching; `struct msm_display_topology` is the reservation contract (`num_lm`, `num_intf`, `num_dspp`, `num_dsc`, `num_cdm`, `cwb_enabled`).
- Dependencies/integration: Pulls in `msm_kms.h` and `dpu_hw_top.h`; relies on `dpu_global_state` from elsewhere for ownership bookkeeping; inline accessors map enum IDs to `rm` arrays by subtracting enum base values.
- Risks: array indexing assumes enum ranges and catalog IDs stay aligned with `*_0` bases; `hw_sspp[SSPP_MAX - SSPP_NONE]` intentionally includes the `SSPP_NONE` offset convention, so callers must use the helper accessors.
- Study notes: This header shows the exact visible RM API surface: init, reserve/release, SSPP reserve/release, assigned-resource lookup, state printing, and direct accessors for INTF/WB/SSPP.

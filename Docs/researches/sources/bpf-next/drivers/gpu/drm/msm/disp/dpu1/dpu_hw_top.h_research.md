# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.h`
- Purpose: top-block API/types for split display, traffic shaper, danger/safe status, vsync source selection, and DP PHY routing.
- Important symbols: `traffic_shaper_cfg`, `split_pipe_cfg`, `dpu_danger_safe_status`, `dpu_vsync_source_cfg`, `enum dpu_dp_phy_sel`, and `struct dpu_hw_mdp_ops`.
- Dependencies: catalog, MDSS enums, and utility types.
- Integration role: defines the callable surface used by KMS and other blocks to program top-level shared DPU state.
- Risks/study notes: `setup_traffic_shaper` exists in the ops table but is not implemented in the visible `dpu_hw_top.c`, implying either dead API surface or implementation elsewhere.

# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.c`
- Purpose: DRM plane implementation for DPU, including atomic checking, bandwidth/clock estimation, virtual-plane resource assignment, multirect decisions, color fill, CSC/scaler setup, QoS/OT/VBIF programming, and hardware flush/update.
- Important symbols: `_dpu_plane_calc_bw()` and `_dpu_plane_calc_clk()` derive per-plane fetch bandwidth and core clock pressure; `dpu_plane_split()` clips a plane against mixer regions and may split each stage into left/right pipe configs; `dpu_plane_virtual_assign_resources()` and helpers decide SSPP allocation and multirect sharing in virtual-plane mode; `dpu_plane_sspp_atomic_update()` is the main per-commit programming path.
- Dependencies: depends on `dpu_hw_sspp` ops, `dpu_kms` perf/catalog/RM state, DRM plane helpers, `msm_format`, VBIF helpers, and common CSC presets from `dpu_hw_util.c`.
- Integration role: this is where abstract DRM plane state becomes concrete SSPP programming, QoS policy, OT limits, and multirect topology for the hardware backend.
- Risks/study notes: resource assignment logic is intricate and version/feature sensitive; multirect sharing requires strict geometry/format constraints and may reuse adjacent plane SSPPs; inline rotation is accepted only when the catalog advertises it and format constraints pass; color-fill uses an internal ABGR8888 format and bypasses most normal QoS/update work.

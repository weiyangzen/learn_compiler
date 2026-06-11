# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.c`
- Purpose: DPU1 resource manager implementation. It instantiates HW block wrappers from the catalog, reserves/release shared display resources per CRTC, reserves SSPPs on demand, and exposes assigned resources/state dumps.
- Important symbols: `dpu_rm_init()` builds `rm->{mixer,merge_3d,pingpong,intf,wb,cwb,ctl,dspp,dsc,sspp,cdm}` arrays from catalog IDs; `reserved_by_other()` is the central ownership test; `_dpu_rm_reserve_lms/ctls/dsc/cdm/cwb_*()` implement topology-driven allocation; `dpu_rm_get_assigned_resources()` filters reserved blocks by type and CRTC.
- Dependencies/integration: Heavily coupled to catalog types (`dpu_mdss_cfg`, per-block cfg structs), HW init helpers (`dpu_hw_*_init`), `dpu_global_state` ownership arrays, DRM CRTC IDs, and tracepoints in `dpu_trace.h`. The pingpong/mixer/DSC pairing rules encode HW topology assumptions.
- Risks: allocation logic is greedy and order-sensitive, so valid alternative packings may be missed; `_dpu_rm_dsc_alloc()` fails immediately on parity mismatch instead of skipping to another DSC; CTL tracepoint uses loop index `i + CTL_0` rather than actual `ctl_idx[i]`, so tracing can misreport which CTL was reserved.
- Study notes: CWB support is parity-based (`odd LM -> odd CWB mux`, `even -> even`) and assumes dedicated `PINGPONG_CWB_*`; `has_legacy_ctls` changes CTL count semantics before/after core major 5; `dpu_rm_print_state()` is the quickest map of live resource ownership.

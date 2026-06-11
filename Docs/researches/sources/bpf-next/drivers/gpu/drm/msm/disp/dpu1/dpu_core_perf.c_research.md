# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.c

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.c`
Purpose: implements bandwidth/clock estimation, validation, runtime voting, and debugfs controls for DPU core performance.

Important symbols/configuration: `enum dpu_perf_mode` introduces normal/minimum/fixed tuning modes; `_dpu_core_perf_calc_bw` sums `plane_fetch_bw`, `_dpu_core_perf_calc_clk` derives a mode clock or per-plane max, `dpu_core_perf_crtc_check` enforces `max_bw_high`, `dpu_core_perf_crtc_update` updates ICC bandwidth and OPP clock votes, `dpu_core_perf_crtc_release_bw` drops votes after frame completion.

Dependencies: uses DRM atomic iteration, DPU CRTC/plane state helpers, interconnect API `icc_set_bw`, power OPP API `dev_pm_opp_set_rate`, debugfs, tracing, and perf config from the catalog.

Integration role: sits between atomic state computation and hardware/runtime PM. `dpu_crtc_atomic_check` populates `new_perf`, `atomic_flush` calls update-before-kickoff, and commit completion / frame-done release paths lower votes later.

Risks: `dpu_crtc_get_client_type()` currently returns `RT_CLIENT` whenever `crtc->state` exists, so NRT behavior is effectively unreachable from visible code; `dpu_core_perf_crtc_check` only uses `max_bw_high`, ignoring low-bandwidth thresholds here; `_dpu_core_perf_crtc_update_bus` ignores `icc_set_bw` return values; “minimum” mode actually drives max core clock in `_dpu_core_perf_get_core_clk_rate`, so naming is counterintuitive.

Study notes: the core idea is two-phase voting: raise bandwidth/clock pre-kickoff when needed, lower them on commit completion or explicit release. Debugfs can force modes and fixed votes for bring-up/testing.

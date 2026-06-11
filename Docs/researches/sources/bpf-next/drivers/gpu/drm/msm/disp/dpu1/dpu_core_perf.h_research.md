# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.h

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.h`
Purpose: type and API declarations for the core performance subsystem.

Important symbols/configuration: `struct dpu_core_perf_params` carries `max_per_pipe_ib`, `bw_ctl`, and `core_clk_rate`; `struct dpu_core_perf` stores platform perf config, current/max clocks, tuning mode, bandwidth-release control, and fixed vote overrides; exported functions cover adjusted clock calculation, CRTC check/update/release, init, and debugfs init.

Dependencies: depends on Linux types, DRM CRTC headers, and `dpu_hw_catalog.h` for `struct dpu_perf_cfg`.

Integration role: shared contract between catalog data, `dpu_kms` state holders, and runtime CRTC code.

Risks: header exposes mutable debug controls directly in the perf struct; no explicit locking contract is documented here, so callers need to respect usage patterns from the `.c` file.

Study notes: most higher-level code only cares about `new_perf` versus `cur_perf` and the exported update/check functions.

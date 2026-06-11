# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_kms.c

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_kms.c`
- Purpose: top-level KMS glue for VC4: atomic check/commit policy, framebuffer creation quirks, CTM/private-object management, load tracking, HVS FIFO/channel assignment, and core clock calculation.
- Important symbols/configuration:
  - Private atomic objects:
    - `vc4_ctm_state` for the single-HVS CTM block.
    - `vc4_load_tracker_state` for aggregate HVS/memory-bus load.
    - `vc4_hvs_state` (from other headers) for per-channel FIFO ownership/load and core clock requirements.
  - Atomic pipeline: `vc4_atomic_check()` combines PV muxing, CTM constraints, generic DRM checks, load tracker checks, and core clock calculation; `vc4_atomic_commit_tail()` sequences the actual commit.
  - PV/HVS muxing differs by generation: `vc4_hvs_pv_muxing_commit()`, `vc5_hvs_pv_muxing_commit()`, `vc6_hvs_pv_muxing_commit()`.
  - VC4-only framebuffer quirk: `vc4_fb_create()` derives modifier from BO tiling state when userspace omits modifiers.
- Dependencies:
  - Heavy DRM atomic/KMS usage, HVS helpers from `vc4_hvs.c`, VC4 CRTC/plane private state, clk API for BCM2711 core/disp clock rate management.
- Integration role:
  - This file is the policy layer above per-block drivers. It decides which HVS FIFO/channel a CRTC gets, enforces CTM/load constraints, coordinates commit ordering, and dynamically raises/lowers HVS core clocks on VC5.
  - HDMI and HVS both depend on outcomes here: FIFO assignment, mux routing, and computed core clock all affect display feasibility.
- Risks:
  - PV mux assignment is stateful across commits and intentionally considers old/new CRTC enable state, not just “currently in atomic state”; this is easy to break with naive refactors.
  - CTM support is intentionally narrow: one CRTC at a time and only coefficients representable in S0.9 hardware format.
  - Load tracker gates VC4 bandwidth but also feeds VC5 core-clock requests, so “debug/perf” state and correctness are partially coupled.
- Study notes:
  - Read `vc4_pv_muxing_atomic_check()` carefully; it explains the persistent FIFO assignment model and why sorting CRTCs by HVS output works for current routing graphs.
  - `vc4_atomic_commit_tail()` is the best single function for understanding commit ordering across HVS, CTM, plane updates, and modeset enable/disable.

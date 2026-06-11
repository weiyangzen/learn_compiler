# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark.c

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark.c`

Purpose: computes, allocates, programs, verifies, and sanitizes SKL-family plane watermarks and DDB/DBUF state, while also controlling SAGV, MBUS joining, and related latency bookkeeping.

Important symbols/configuration:
- Global DBUF state: `struct intel_dbuf_state` tracks per-pipe DDB ranges, slice assignments, enabled slices, MBUS-join state, and `mdclk_cdclk_ratio`.
- Watermark math: `struct skl_wm_params`, `skl_compute_wm_params()`, `skl_compute_plane_wm()`, `skl_compute_wm_levels()`, `skl_compute_transition_wm()`.
- Plane/pipe builders: `skl_build_plane_wm()`, `icl_build_plane_wm()`, `skl_build_pipe_wm()`, `skl_compute_wm()`.
- DDB allocation: `skl_crtc_allocate_ddb()`, `skl_crtc_allocate_plane_ddb()`, `skl_compute_ddb()`, `skl_ddb_allocation_overlaps()`.
- DBUF slice policy tables: `icl_allowed_dbufs`, `tgl_allowed_dbufs`, `dg2_allowed_dbufs`, `adlp_allowed_dbufs`; `skl_compute_dbuf_slices()` selects per-platform mapping.
- SAGV/IPC control: `intel_has_sagv()`, `intel_sagv_pre/post_plane_update()`, `skl_sagv_enable()/disable()`, `skl_watermark_ipc_*()`.
- State readback/debug/verification: `skl_wm_get_hw_state()`, `intel_wm_state_verify()`, debugfs handlers, verbose `skl_print_wm_changes()`.

Dependencies:
- Consumes plane state from `intel_plane`, scaler limits from `skl_scaler`, register definitions from `skl_universal_plane_regs.h` and `skl_watermark_regs.h`, power and pcode accessors, DRAM info, CDCLK state, VRR/prefill helpers, and atomic global-state infrastructure.

Integration role:
- Produces `crtc_state->wm.skl.*` data consumed by plane update code in `skl_universal_plane.c`.
- Mediates between abstract plane visibility/data rate and hardware DBUF/DDB programming limits.
- Coordinates platform power-saving features with display safety constraints.

Risks:
- The logic mixes exact formulas, heuristics, and many generation/workaround branches; small changes can create underruns or reject valid modes.
- DDB allocation depends on global cross-pipe state and serialization; async flip explicitly blocks DDB/WM changes.
- BIOS/hardware sanitization paths (`skl_dbuf_sanitize()`, `skl_mbus_sanitize()`) show inherited state can be invalid in practice.
- Several comments call out incomplete understanding or heuristic assumptions, especially around ICL slice rules, prefill, and method selection.

Study notes:
- Read in layers: watermark math helpers, then plane/pipe build functions, then DDB allocation, then SAGV/MBUS orchestration.
- `skl_compute_wm()` is the high-level entry point for atomic check; it reveals ordering: build raw WMs -> compute DDB -> select SAGV WM set -> mark affected planes.
- `intel_wm_state_verify()` is useful for understanding what the software considers architecturally significant.

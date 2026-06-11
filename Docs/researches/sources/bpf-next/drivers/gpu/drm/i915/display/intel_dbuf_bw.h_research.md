# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dbuf_bw.h

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dbuf_bw.h`
- Purpose: public declarations for DBUF-bandwidth global-state access, initialization, CDCLK calculation, and hardware-state synchronization helpers.
- Important symbols: `intel_dbuf_bw_init()`, `intel_dbuf_bw_calc_min_cdclk()`, `intel_dbuf_bw_min_cdclk()`, `intel_dbuf_bw_update_hw_state()`, `intel_dbuf_bw_crtc_disable_noatomic()`, and the state accessor helpers.
- Dependencies: includes `<drm/drm_atomic.h>` and forward-declares i915 types.
- Integration role: exposes the DBUF-bandwidth model to atomic/CDCLK/display management code without leaking internal struct layout.
- Risks: no direct risks visible; the real complexity is in the C implementation.
- Study notes: the API shape makes clear this subsystem is global-state-oriented rather than per-CRTC standalone logic.

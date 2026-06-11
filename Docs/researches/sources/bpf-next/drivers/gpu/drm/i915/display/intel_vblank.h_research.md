# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vblank.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vblank.h`
- Purpose: header exporting vblank/scanline/timing helpers and the vblank-evasion context structure.
- Important symbols: `struct intel_vblank_evade_ctx`, mode-geometry helpers, timestamp/scanline APIs, active-timing update API, `intel_pre_commit_crtc_state()`, and `intel_crtc_vblank_length()`.
- Dependencies: forward declarations only plus basic kernel time/types.
- Integration role: shared interface for atomic commit code and display pipe code that must reason about vblank windows, active timings, or scanline position.
- Risks: callers of `intel_vblank_evade()` must already have vblank interrupts enabled; that contract is only documented here and enforced implicitly by usage.
- Study notes: this header is a concise map of the services implemented in `intel_vblank.c`; `intel_vblank_evade_ctx` is the most important cross-file data structure.

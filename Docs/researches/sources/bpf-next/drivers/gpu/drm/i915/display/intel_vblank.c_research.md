# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vblank.c

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vblank.c`
- Purpose: implements vblank/frame-count/scanline/timestamp logic for Intel display pipes, including platform quirks, VRR-aware timing updates, and “vblank evasion” for safe register programming around latch points.
- Important symbols: `i915_get_vblank_counter()`, `g4x_get_vblank_counter()`, `intel_crtc_get_vblank_timestamp()`, `intel_get_crtc_scanline()`, `intel_crtc_update_active_timings()`, `intel_vblank_evade_init()`, `intel_vblank_evade()`, and helpers like `intel_mode_vblank_start()` / `intel_mode_vtotal()`.
- Core logic: derives frame/vblank count either from frame+pixel counters or dedicated frame counters; computes scanline from either `PIPEDSL` or timestamp registers on problematic outputs; adjusts scanline interpretation with `intel_crtc_scanline_offset()`; updates active timing constants during VRR/LRR changes under careful locking; and waits outside a critical scanline window before double-buffered register writes.
- Dependencies: DRM vblank/timestamp helpers, MMIO register access, VRR helpers, color/DSB checks, jiffies/time conversion helpers, and i915 uncore locking on builds that need cacheline-serialized register reads.
- Integration role: provides the low-level timing truth used by vblank interrupt handling, timestamping, atomic commit synchronization, and some output-specific workarounds such as TV and VLV/CHV DSI behavior.
- Risks: hardware timing semantics vary by generation and output type; comments explicitly call out HSW DSL read quirks, TV-output frame-counter breakage, DSI early scanline behavior, and HDMIs having different scanline offsets on HSW+. Incorrect locking would yield inconsistent timestamps during seamless timing changes.
- Study notes: the big block comment at the top is foundational. Then read `__intel_get_crtc_scanline()`, `i915_get_crtc_scanoutpos()`, and `intel_vblank_evade_*()` together, since they define how the driver reasons about “where the beam is” and when atomic updates are safe.

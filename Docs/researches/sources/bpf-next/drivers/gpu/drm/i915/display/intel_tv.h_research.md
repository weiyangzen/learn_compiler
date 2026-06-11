# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tv.h`
- Purpose: public init hook for integrated TV support.
- Important symbols: `intel_tv_init(struct intel_display *display)`.
- Configuration detail: under `I915` it is declared normally; otherwise a stub inline does nothing.
- Integration role: allows higher-level display initialization code to probe/create the TV encoder/connector when supported.
- Risks: functionality is entirely compile-time gated; non-I915 consumers silently get no TV support.
- Study notes: minimal header; the substantive behavior is all in `intel_tv.c`.

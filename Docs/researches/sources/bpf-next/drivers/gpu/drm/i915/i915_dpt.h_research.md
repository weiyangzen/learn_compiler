# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_dpt.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dpt.h`
- Purpose: public DPT helpers and interface export.
- Important symbols: `i915_dpt_to_vm()`, `i915_dpt_pin_to_ggtt()`, `i915_dpt_unpin_from_ggtt()`, `i915_dpt_offset()`, `i915_display_dpt_interface`.
- Dependencies/integration: used by display-side code managing DPT lifecycle and mapping.
- Risks: callers own pin/unpin pairing.
- Study notes: pairs directly with the implementation file and exposes only the minimal control surface.

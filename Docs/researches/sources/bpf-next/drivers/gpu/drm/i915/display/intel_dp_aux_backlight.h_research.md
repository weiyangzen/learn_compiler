# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.h`
- Purpose: public declaration for AUX backlight initialization.
- Important symbols/config:
  - `int intel_dp_aux_init_backlight_funcs(struct intel_connector *intel_connector);`
- Dependencies:
  - Only forward-declares `struct intel_connector`.
- Integration role:
  - Minimal interface used by DP/eDP bring-up code to install AUX backlight callbacks.
- Risks:
  - None visible here; purely a narrow API surface.
- Study notes:
  - The real behavior is entirely in the `.c` file; this header exists to keep DP display code loosely coupled.

# Research: sources/bpf-next/include/drm/intel/i915_component.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/i915_component.h`
Defines cross-component IDs in `enum i915_component_type` and an `i915_audio_component` that extends `drm_audio_component` with per-port sample-rate state. Dependency surface is small (`drm_audio_component.h`), and the integration role is direct communication between i915 and companion drivers such as HDA; the main study note is the manual contract that `MAX_PORTS` must stay synchronized with `I915_MAX_PORTS`, which is a maintenance risk.

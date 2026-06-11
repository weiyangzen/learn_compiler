# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reset.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reset.h`
- Purpose: public reset API for the display subdriver, exposing the prepare/finish pair and a `modeset_stuck_fn` callback type used to break wedged modesets.
- Important details: the interface is intentionally small and stateful; integration relies on callers pairing `intel_display_reset_prepare()` with `intel_display_reset_finish()`. Study note: `intel_display_reset_test()` is a policy query over `display->params.force_reset_modeset_test`, not a reset action.

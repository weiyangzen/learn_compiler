# Research: sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_step.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_step.h`
Maps `intel_step` to xe’s `xe_step` type via `xe_step_types.h`. This is a naming bridge for reused display code. Risk is mostly semantic: it assumes the xe step type is layout/behavior-compatible with what shared code expects.

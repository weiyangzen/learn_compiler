# Research: sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_clock_gating.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_clock_gating.h`
Another pure passthrough wrapper into i915 display clock-gating definitions. Its role is source compatibility for shared display code. Risk is low here but upstream header churn can silently affect xe.

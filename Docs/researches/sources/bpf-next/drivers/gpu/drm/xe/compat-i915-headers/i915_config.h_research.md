# Research: sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_config.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_config.h`
Minimal compatibility shim exposing `i915_fence_timeout()` for xe-side i915-derived code. It depends on `<linux/sched.h>` and returns `MAX_SCHEDULE_TIMEOUT` unconditionally. Integration role is keeping shared display code building without importing full i915 config behavior; risk is semantic drift if i915’s timeout policy changes.

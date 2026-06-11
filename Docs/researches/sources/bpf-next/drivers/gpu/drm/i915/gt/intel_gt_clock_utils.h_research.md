# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.h`
- Purpose: exported timing/frequency conversion interface.
- Important symbols: `intel_gt_init_clock_frequency()`, `intel_gt_check_clock_frequency()`, `intel_gt_*_interval_to_ns()`, `intel_gt_ns_to_*()`.
- Dependencies/integration: used by PM/RPS/telemetry code; debug checker is compiled out unless `CONFIG_DRM_I915_DEBUG_GEM`.
- Risks/study notes: conversion helpers assume `gt->clock_frequency` was initialized correctly first.

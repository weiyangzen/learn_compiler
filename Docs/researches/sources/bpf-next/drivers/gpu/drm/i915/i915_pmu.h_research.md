# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_pmu.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pmu.h`
- Purpose: declarations and type definitions for the i915 PMU subsystem.
- Important symbols: tracked-event enums (`__I915_PMU_*_ENABLED`), sampler slots (`__I915_SAMPLE_*`), `I915_PMU_MASK_BITS`, `struct i915_pmu_sample`, and the main `struct i915_pmu` holding perf registration state, enable masks, timer, samples, and sysfs attribute backing storage.
- Dependencies/integration: included by driver code that registers/unregisters PMU support or notifies GT park/unpark transitions; stubs compile out behavior when `CONFIG_PERF_EVENTS` is disabled.
- Risks: fixed `I915_PMU_MAX_GT` and mask sizing are compile-time assumptions shared with config decoding in `i915_pmu.c`; any GT-count expansion would need coordinated updates.
- Study notes: read together with `i915_pmu.c`; this header mainly captures PMU state layout and feature gating.

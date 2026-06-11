# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt.h`
- Purpose: public GT interface/header with helper macros, iteration macros, and lifecycle/function declarations.
- Important symbols: GT/IP matching macros `IS_GFX_GT_IP_RANGE`, `IS_MEDIA_GT_IP_RANGE`, `IS_*_STEP`; iterators `for_each_gt`, `for_each_engine`, `for_each_engine_masked`; status helpers `intel_gt_has_unrecoverable_error()`, `intel_gt_is_wedged()`, `intel_gt_scratch_offset()`.
- Dependencies/integration: imports GT/reset/engine type headers and exposes cross-subsystem entry points used by IRQ, PM, sysfs/debugfs, engine code, and uc code.
- Risks/study notes: macros encode hardware assumptions with `BUILD_BUG_ON_ZERO`; `intel_gt_is_wedged()` asserts consistency between terminal wedge bits and `I915_WEDGED`; iteration helpers assume sparse arrays with NULL holes.

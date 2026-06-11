# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_drv.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_drv.h`
Purpose and integration: central private driver header. It defines `struct drm_i915_private`, major sub-structures (`i915_dsm`, `i915_gem_mm`, `i915_virtual_gpu`), core accessors (`to_i915()`, `to_gt()`), and a large platform/feature macro layer used across the driver.

Important symbols/config: `drm_i915_private` aggregates DRM core state, display pointer, runtime/device info, uncore, vGPU/GVT, GMCH, engine registries, workqueues, GEM/MM state, runtime PM, GT pointers, PMU, TTM device, and many locks/lists. Macros such as `GRAPHICS_VER()`, `IS_*`, `HAS_*`, `INTEL_PPGTT()`, and subplatform helpers encode most platform dispatch decisions visible elsewhere. `INTEL_DISPLAY_MEMBER_STATIC_ASSERT` expectations from `i915_driver.c` rely on `drm` followed by `display`.

Risks and study notes: this header is the semantic backbone of the subset. Many behaviors in other files are opaque without expanding these macros. Changes here are high blast-radius: field layout, feature flags, or platform predicates can alter probe, ioctl exposure, PM, memory management, and error capture everywhere.

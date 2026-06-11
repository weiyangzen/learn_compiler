# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_selftest.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_selftest.h`
- Purpose: build-time/runtime selftest interface definitions and helper macros.
- Important symbols/config: `struct i915_selftest`, test entrypoints (`i915_mock_selftests`, `i915_live_selftests`, `i915_perf_selftests`), `struct i915_subtest`, `i915_subtests()/i915_live_subtests()/intel_gt_live_subtests()`, `I915_SELFTEST_DECLARE/ONLY/EXPORT`.
- Dependencies/integration: conditionally exposes declarations from selftest headers and injects selftest-only fields into production structs via macros.
- Risks: code using `I915_SELFTEST_DECLARE()` or `I915_SELFTEST_ONLY()` changes struct layout/behavior across configs; readers must keep `CONFIG_DRM_I915_SELFTEST` in mind.
- Study notes: this header is the switchboard for optional mock/live/perf test plumbing, not test logic itself.

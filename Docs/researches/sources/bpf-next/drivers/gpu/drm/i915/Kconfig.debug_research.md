# Research: sources/bpf-next/drivers/gpu/drm/i915/Kconfig.debug

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/Kconfig.debug`
- Purpose: developer/debug-focused Kconfig for i915 diagnostics, selftests, verbose tracing, and stricter build behavior.
- Important symbols/config: `DRM_I915_DEBUG` fans out into many subordinate debug features; `DRM_I915_WERROR` adds `-Werror`; selftests can run at module load with `i915.selftest`.
- Dependencies: mostly gated by `EXPERT`, sometimes `!COMPILE_TEST`, and select debug/test subsystems like `DEBUG_FS`, `STACKTRACE`, `FAULT_INJECTION`, `SW_SYNC`.
- Integration role: toggles build-time and runtime instrumentation for development and CI.
- Risks/study notes: several options explicitly warn about performance impact, fatal BUGs, or dangerous hardware-side effects.

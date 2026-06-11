# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs.c`
- Purpose: registers major i915 debugfs nodes and implements several info/control handlers.
- Important symbols: `i915_debugfs_register()`, `i915_debugfs_describe_obj()`, info callbacks (`i915_capabilities`, `i915_engine_info`, `i915_runtime_pm_status`, etc.), writable controls like `i915_wedged`, `i915_perf_noa_delay`, and `i915_gem_drop_caches`.
- Dependencies/integration: debugfs, DRM seq/printer helpers, GT/PM/reset/RPS/GEM/display state, and object/VMA internals. `i915_bo.c` reuses `i915_debugfs_describe_obj()`.
- Risks: debugfs write handlers can force resets, drop caches, or pin forcewake; they are debugging interfaces with real side effects. Object description walks VMA lists with lock dropping/reacquiring.
- Study notes: good map of operational observability; `DROP_*` flags show the intended cache/retire/debug controls.

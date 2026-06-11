# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_uncore.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_uncore.c`
Selftests for i915 uncore tables and forcewake behavior. `intel_fw_table_check()` validates forcewake ranges for monotonicity, non-empty spans, and optional “watertight” coverage; `intel_shadow_table_check()` performs similar validation for shadowed MMIO ranges across multiple platform tables; `intel_uncore_mock_selftests()` runs those static validators over compile-time tables. Live coverage is via `live_fw_table()` and `live_forcewake_ops()`, the latter probing per-engine forcewake-protected registers, explicitly flushing delayed forcewake release timers, and asserting reads behave differently inside vs. outside a forcewake section. Dependencies are deep uncore/runtime-PM/engine internals and platform macros; integration role is regression detection for MMIO/forcewake metadata and runtime sequencing. Risks: `live_forcewake_ops()` is intentionally gated behind `CONFIG_DRM_I915_SELFTEST_BROKEN`, assumes fragile cross-gen behavior, uses timer cancellation and direct register reads, and may fail from external powerwell interference rather than a pure software bug.

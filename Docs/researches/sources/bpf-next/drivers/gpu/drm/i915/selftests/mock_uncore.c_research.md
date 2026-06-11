# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_uncore.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_uncore.c`
Supplies inert MMIO accessors for a mock uncore. Macro-generated `nop_read*` return zero and `nop_write*` discard writes; `mock_uncore_init()` calls `intel_uncore_init_early()` and installs those raw MMIO vfns. Dependencies are uncore init macros and i915 device/GT conversion; integration role is enabling code paths that require an initialized uncore object while guaranteeing no hardware side effects. Risk: always-zero reads can hide bugs if tests accidentally depend on realistic register state.

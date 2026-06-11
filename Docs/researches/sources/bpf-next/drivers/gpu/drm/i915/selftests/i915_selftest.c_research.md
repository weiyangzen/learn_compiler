# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_selftest.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_selftest.c`
Purpose: core selftest runner, registry expansion site, filter handling, setup/teardown helpers, timeout/random-seed plumbing, and module parameters.

Important symbols/configuration: global `i915_selftest`; macro inclusion of `i915_*_selftests.h` builds enums and `struct selftest` tables; `__run_selftests()` seeds randomness, sets default enabled tests, and runs selected suites; `apply_subtest_filter()` parses `st_filter` tokens with optional `caller/name` and `!` exclusion; exported runners are `i915_mock_selftests`, `i915_live_selftests`, `i915_perf_selftests`; `__i915_subtests()` is the generic subtest harness used by subsystem files.

Dependencies/integration: touches GT idle/wedge checks, GSC/HuC wait flows, runtime PM, flush/drain helpers, and module parameter infrastructure.

Risks: macro-generated module param names embed source line numbers, so edits can rename knobs; filter parsing is permissive but string-based; live/perf runners wait for firmware-side initialization and may delay test startup significantly.

Study notes: this file defines the execution model: whole-suite enable flags, per-subtest booleans, reproducible randomness, timeout policy, and standard live teardown via `igt_flush_test()` plus freed-object draining.

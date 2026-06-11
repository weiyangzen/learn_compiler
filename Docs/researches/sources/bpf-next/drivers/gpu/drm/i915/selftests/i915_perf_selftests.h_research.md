# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_perf_selftests.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_perf_selftests.h`
Purpose: registry of perf-oriented selftests.

Important symbols/configuration: lists `engine_cs`, `request`, `migrate`, and `region` perf suites.

Dependencies/integration: macro-expanded by `i915_selftest.c` into enums, dispatch tables, and module params.

Risks: test names become user-visible selectors.

Study notes: separates throughput/latency benchmarking suites from correctness-only live/mock suites.

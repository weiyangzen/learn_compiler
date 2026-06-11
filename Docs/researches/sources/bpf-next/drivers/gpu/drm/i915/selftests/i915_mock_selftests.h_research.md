# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_mock_selftests.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_mock_selftests.h`
Purpose: declarative registry of mock selftests.

Important symbols/configuration: same `selftest(name, function)` pattern as live tests; includes mock suites such as `objects`, `vma`, `gtt`, `memory_region`.

Dependencies/integration: included by `i915_selftest.c` to generate enums, tables, and per-subtest module parameters.

Risks: ordering matters for setup assumptions and reproducibility.

Study notes: this header defines the mock-only execution surface; useful for mapping which subsystems have pure-software coverage.

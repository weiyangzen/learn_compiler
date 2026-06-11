# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_live_test.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_live_test.h`
Purpose: interface for live-test wrappers.

Important symbols/configuration: `struct igt_live_test` stores `i915`, caller/name strings, and reset counters indexed by GT/engine; exports `igt_live_test_begin/end`.

Dependencies/integration: sized by `I915_MAX_GT` and `I915_NUM_ENGINES`.

Risks: counter arrays encode engine/GT dimensions at compile time.

Study notes: compact state carrier for reset-aware tests.

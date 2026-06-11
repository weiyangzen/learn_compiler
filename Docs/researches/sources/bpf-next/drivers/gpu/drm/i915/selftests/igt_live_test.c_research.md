# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_live_test.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_live_test.c`
Purpose: reusable begin/end wrapper for live tests that need pre/post idle and reset-detection guarantees.

Important symbols/configuration: `igt_live_test_begin()` records global and per-engine reset counters after forcing all GTs idle; `igt_live_test_end()` runs `igt_flush_test()` and compares reset counters to detect unexpected GPU/engine resets.

Dependencies/integration: depends on GT iteration, reset counters in `gpu_error`, and flush helper.

Risks: only detects resets that increment the tracked counters; used as a correctness fence around more invasive live suites.

Study notes: this is the canonical guardrail for tests that must prove “no hidden reset happened”.

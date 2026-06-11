# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine.c`
Purpose: top-level live-selftest dispatcher for engine tests.

Important symbols/configuration:
- `intel_engine_live_selftests()` currently runs only `live_engine_pm_selftests`.

Dependencies:
- Requires `i915_selftest.h` and `selftest_engine.h`.

Integration role:
- Provides a stable aggregation point even though only one engine selftest family is enabled here.

Risks:
- Minimal logic; expansion point rather than substantive code.

Study notes:
- Useful as a map of which engine-oriented selftest groups are considered active in this build subset.

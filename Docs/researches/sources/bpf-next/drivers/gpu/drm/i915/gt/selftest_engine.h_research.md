# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine.h

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine.h`
Purpose: declaration header for engine selftest groups.

Important symbols/configuration:
- Declares `live_engine_pm_selftests(struct intel_gt *gt)`.

Dependencies:
- Forward-declares `struct intel_gt`.

Integration role:
- Shared interface between dispatcher and implementation files.

Risks:
- None visible; very small contract surface.

Study notes:
- Confirms `selftest_engine_pm.c` is the active implementation behind `selftest_engine.c`.

# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_reset.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_reset.h`
- Purpose: public reset/wedge API and helper declarations.
- Important symbols/configuration: error-capture flag, reset lock/unlock APIs, wedge APIs, engine/GT reset entrypoints, GuC reset, timeout wedge helper macro, capability queries, and WA query `intel_engine_reset_needs_wa_22011802037()`.
- Dependencies/integration: couples `intel_gt`, `intel_engine_cs`, and request error handling to the reset subsystem.
- Risks/study notes: callers must obey lock semantics around `intel_gt_reset_*lock*()` because global reset can clobber shared resources.

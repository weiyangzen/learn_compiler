# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.h`
- Purpose: public declarations for heartbeat init/control and GT-wide park/unpark helpers.
- Important symbols: `intel_engine_init_heartbeat()`, `intel_engine_set_heartbeat()`, `intel_engine_{park,unpark}_heartbeat()`, `intel_gt_{park,unpark}_heartbeats()`, `intel_engine_pulse()`, `intel_engine_flush_barriers()`.
- Dependencies: forward declarations only.
- Integration role: minimal API boundary for PM and debug/control paths.
- Risks: policy is entirely in the `.c`; this header only exposes entry points.
- Study notes: compact surface; useful for locating where heartbeat functionality is invoked.

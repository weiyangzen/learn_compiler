# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine.h`
- Purpose: engine-wide public interface and macros for MMIO access, engine masks, status-page access, engine capability checks, dumps, virtual/parallel engine support, and request submission helpers.
- Important symbols: `ENGINE_READ/WRITE*` macros, engine-mask helpers (`RCS_MASK`, `CCS_MASK`, etc.), HWSP constants (`I915_GEM_HWS_*`), `intel_engine_*` function declarations, `intel_engine_create_virtual()`, `intel_engine_has_heartbeat()`.
- Dependencies: uncore/MMIO helpers, engine/GT/request/timeline types, PMU/selftest/workaround infrastructure.
- Integration role: primary umbrella header for the engine subsystem; many other files depend on its macros, register access wrappers, and function contracts.
- Risks: macro-heavy API can hide ordering/side effects; some helpers encode hardware assumptions like engine-class masks and status-page layout.
- Study notes: use this as the glossary for engine concepts before diving into `intel_engine_cs.c` and PM/heartbeat code.

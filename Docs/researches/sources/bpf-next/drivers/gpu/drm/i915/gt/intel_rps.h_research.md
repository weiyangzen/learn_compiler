# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rps.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rps.h`
- Purpose: public interface for RPS control/query APIs and inline flag helpers.
- Important symbols: lifecycle (`intel_rps_init*`, `enable/disable`, `park/unpark`), boosting (`intel_rps_boost`, `set/get_boost_frequency`, `dec_waiters`), setters/getters for min/max/thresholds, frequency conversion helpers, IRQ handlers, dumps, and inline state-bit accessors for `ENABLED`, `ACTIVE`, `INTERRUPTS`, `TIMER`.
- Dependencies: `intel_rps_types.h` and `i915_reg_defs.h`; forward declares `i915_request` and `drm_printer`.
- Integration role: central contract consumed by other GT/display code without exposing implementation internals from `intel_rps.c`.
- Risks/study notes: users of `intel_rps_set()` must already hold `rps->lock` per implementation assertions. The header makes clear there are two orthogonal runtime modes: interrupt-driven and timer-driven.

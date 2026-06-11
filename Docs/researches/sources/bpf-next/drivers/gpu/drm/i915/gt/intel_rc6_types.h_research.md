# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rc6_types.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rc6_types.h`
- Purpose: RC6 state storage and residency-type enum definitions.
- Important symbols/configuration: `enum intel_rc6_res_type`, `struct intel_rc6` fields for residency accumulators, control bits, PCTX object, and support/enabled/manual/wakeref flags.
- Dependencies/integration: embedded in GT state and consumed by RC6 implementation.
- Risks/study notes: software residency accumulation depends on persisted `prev_hw_residency` and `cur_residency`; this struct holds both control and accounting state.

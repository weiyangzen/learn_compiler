# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.c`
- Purpose: derives GT timestamp/reference clock frequency across generations and provides clock/PM interval conversion helpers.
- Important symbols: per-gen readers `gen11_read_clock_frequency()`, `gen9_read_clock_frequency()`, `gen6_*`, `gen5_*`, `g4x_*`, `gen4_*`; public helpers `intel_gt_init_clock_frequency()`, `intel_gt_clock_interval_to_ns()`, `intel_gt_ns_to_pm_interval()`.
- Dependencies/integration: reads uncore MMIO like `CTC_MODE`, `RPM_CONFIG0`, `GEN9_TIMESTAMP_OVERRIDE`; used by PM/RPS/timing-sensitive code and debug checking.
- Risks/study notes: generation-specific math is hardware-contract heavy; gen11 has special `CTX_TIMESTAMP` period handling; SNB `ns_to_pm_interval()` rounds to multiples of 25 as a hang workaround.

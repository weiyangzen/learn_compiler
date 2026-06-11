# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rps_types.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rps_types.h`
- Purpose: structural state definitions for RPS, including IPS accounting and frequency-cap metadata.
- Important structs: `intel_ips` for Ironlake power estimation counters/constants, `intel_rps_ei` for manual residency sampling, `intel_rps_freq_caps` for RP0/RP1/RPn hardware caps, and `intel_rps` itself.
- Key `intel_rps` fields: locks, timer/work item, event masks, cached/soft/hard frequencies, `last_adj`, interactive power-mode thresholds, waiter count, boost counter, EI sample state, and embedded IPS state.
- Dependencies: basic kernel synchronization/time/workqueue types.
- Integration role: shared state layout used across GT PM, RPS control code, and any code reading flags/frequency values.
- Risks/study notes: comments distinguish hardware limits, soft limits, and overclock range; that distinction is essential for reading setter paths in `intel_rps.c`.

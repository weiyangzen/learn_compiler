# Research: sources/bpf-next/arch/powerpc/perf/vpa-pmu.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/vpa-pmu.c`
Purpose: simple perf PMU for VPA-based virtualization counters such as L1<->L2 context-switch latency and aggregated L2 runtime.
Key symbols/config: event IDs `L1_TO_L2_CS_LAT`, `L2_TO_L1_CS_LAT`, `L2_RUNTIME_AGG`, custom sysfs show helper, `get_counter_data()`, `vpa_pmu_add/read/del`, `vpa_pmu`.
Dependencies/integration: depends on KVM HV helpers (`kvmhv_get_*`, `kvmhv_set_l2_counters_status`), only supports counting mode, and registers as `vpa_pmu` on PowerVM LPAR hosts, not guests.
Risks/study notes: `read()` accumulates deltas from `prev_count` but does not refresh `prev_count`, so repeated reads appear suspect from this snippet alone; counter enable/disable is CPU-local and tied to add/del rather than full multiplexed scheduling.

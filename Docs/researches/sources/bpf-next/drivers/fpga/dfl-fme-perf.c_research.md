# Research: sources/bpf-next/drivers/fpga/dfl-fme-perf.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-perf.c`
- Purpose: perf PMU driver for FME global performance counters across clock, cache, fabric, VT-d, and VT-d SIP domains.
- Important symbols: PMU config encoding uses `event`, `evtype`, and `portid`; per-domain `fme_perf_event_ops` validate event legality and read counters; `fme_perf_pmu_register()` installs a named PMU (`dfl_fme%d`).
- Dependencies/integration: uses `perf_pmu_register`, CPU hotplug callbacks, and dynamic event attribute groups; some events are only visible for `GLOBAL_IPERF` vs `GLOBAL_DPERF`.
- Risks: fabric counters are shared and modeful, so concurrent events with different `portid` modes are rejected with `-EOPNOTSUPP`; the PMU is CPU-pinned and migrated on CPU hotplug; counter reads depend on event-code latching and timeout polling.
- Study notes: `fme_read_perf_cntr_reg()` works around split 32-bit `readq` implementations; empty `"events"` group is populated via `pmu->attr_update`.

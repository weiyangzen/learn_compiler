# Research: sources/bpf-next/drivers/perf/marvell_pem_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/marvell_pem_pmu.c`
- Purpose: Marvell PEM (PCIe root complex) PMU driver exposing fixed free-running counters for inbound/outbound TLPs, DWORDs, inflight counts, reads, and ATS activity.
- Important symbols: `enum pem_events`, `eventid_to_offset_table[]`, `pem_perf_event_init/add/start/stop`, and the simple `readq_relaxed()`-based counter reads.
- Hardware model: there is no event programming; each event ID maps directly to a dedicated 64-bit counter offset, and perf just snapshots deltas.
- Configuration surface: `events/`, `format/event`, and `cpumask`; there is no per-event filter or identifier attribute.
- Dependencies: ACPI platform enumeration, perf core, and CPU hotplug for ownership migration.
- Integration role: probe maps a single MMIO resource, assigns the current CPU as owner, registers a hotplug instance, and then registers a perf PMU named from the resource base.
- Risk: `cpuhp_state_add_instance_nocalls()` in probe is not checked for failure before PMU registration.
- Risk: fixed counters mean no multiplexing or isolation; grouped events only validate PMU homogeneity, not any hardware scheduling constraint.
- Study notes: this is the simplest file in the set; it is useful as a baseline for understanding the minimum perf PMU plumbing when the hardware already exposes fixed free-running counters.

# Research: sources/bpf-next/drivers/perf/nvidia_t410_cmem_latency_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/nvidia_t410_cmem_latency_pmu.c`
- Purpose: NVIDIA Tegra410 CPU memory latency PMU driver that aggregates per-memory-controller request and cumulative-outstanding counters across 14 instances.
- Important symbols: `CMEM_LAT_*` registers, `read_counter_fn[]`, `cmem_lat_pmu_enable/disable`, and the per-socket CPU ownership model mirroring the C2C driver.
- Configuration surface: `format/event`, `events/` (`cycles`, `rd_req`, `rd_cum_outs`), `identifier`, `cpumask`, and `associated_cpus`.
- Dependencies: ACPI UID/HID, one MMIO resource per instance plus a broadcast region, perf core, and dynamic cpuhotplug state.
- Integration role: probe derives the socket from ACPI UID, maps 14 instance windows plus one broadcast window, computes associated CPUs from `cpu_to_node()`, clears hardware counters once, then registers the PMU.
- Counter model: cycle count is read from instance 0 only; request/AOR counts sum MC0/MC1/MC2 across all instances, with overflow warnings emitted from status bits.
- Risk: `cmem_lat_pmu_start()` only clears software state and does not snapshot current hardware counts, so first reads may include counts that happened before the event logically started.
- Risk: status overflow bits are only warned on during reads and only cleared through the global `CMEM_LAT_CTRL_CLR` path, so overflow indications may be sticky and noisy.
- Study notes: the structure and hotplug model are very close to the NVIDIA C2C driver; the main difference is that this PMU has no peer filtering and uses a global clear-on-disable path.

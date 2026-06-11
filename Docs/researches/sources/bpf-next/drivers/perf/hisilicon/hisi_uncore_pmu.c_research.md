# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.c`
- Purpose: shared HiSilicon uncore PMU framework implementing generic perf PMU hooks, sysfs helpers, IRQ overflow handling, event scheduling, CPU hotplug migration, and topology discovery.
- Important symbols: `struct hisi_pmu`, `struct hisi_uncore_ops`, `hisi_uncore_pmu_event_init/add/del/start/stop/read`, `hisi_uncore_pmu_isr`, and `hisi_uncore_pmu_online_cpu/offline_cpu`.
- Dependencies: Linux perf core, cpuhotplug, IRQ APIs, MPIDR topology decoding, and per-driver `ops` callbacks for register-specific behavior.
- Integration role: concrete drivers provide MMIO details and event lists, then reuse this file for almost all perf lifecycle handling; `hisi_pmu_init()` is the final adapter that fills `struct pmu`.
- Event model: shared uncore counters reject sampling and per-task use, force all events onto a single owner CPU, validate group size against `num_counters`, and reload counters to `2^(counter_bits-1)` to make overflow handling safer.
- Topology logic: `hisi_read_sccl_and_ccl_id()` interprets MPIDR differently for TSV110 MT, other MT parts, and non-MT parts; `hisi_pmu_cpu_is_associated_pmu()` and the hotplug callbacks use that to prefer nearby CPUs.
- Risk: the framework assumes concrete PMU filter state is safe to toggle per event; that is only true if the underlying PMU has per-counter filter registers, which several concrete drivers here do not.
- Study notes: the key reading path is `event_init` -> `add` -> `start` -> IRQ `event_update/set_event_period`; understanding those functions makes the concrete drivers much easier to read.

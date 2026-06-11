# Research: sources/bpf-next/drivers/perf/qcom_l2_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/qcom_l2_pmu.c`
- Purpose: Qualcomm Kryo L2 cache PMU driver that aggregates one perf PMU over multiple per-cluster hardware PMUs and enforces the L2 event-group exclusivity rules.
- Important symbols: `struct l2cache_pmu`, `struct cluster_pmu`, `L2_EVT_CODE/GROUP`, `l2_cache_get_event_idx()`, `cluster_pmu_set_resr()`, and `l2_cache_handle_irq()`.
- Hardware model: generic events are encoded as `0xCCG` where `CC` is the event code and `G` is the group; only one event per group may be active in a cluster. The cycle counter is separate and uses `L2CYCLE_CTR_RAW_CODE`.
- Dependencies: Kryo indirect L2 accessors from `soc/qcom/kryo-l2-accessors.h`, ACPI child devices per cluster, per-cluster IRQs, cpuhotplug, and perf core.
- Integration role: the parent platform device registers one logical PMU, while child devices supply cluster IDs and IRQs; per-CPU state maps each CPU to a cluster and chooses one online CPU per cluster to own perf context and IRQ affinity.
- Configuration surface: `format/` exposes `l2_code`, `l2_group`, and `event`; `events/` contains a small named catalog; `cpumask` reports the current owner CPUs across clusters.
- Risk: `l2_cache_associate_cpu_with_cluster()` derives the target cluster from `read_cpuid_mpidr()` on the current executing CPU, not explicitly from the `cpu` argument, so correctness depends on hotplug callbacks running on the target CPU.
- Risk: group validation enforces column exclusion but does not pre-check total free counters across the cluster; overcommit is deferred to `add()` returning `-EAGAIN`.
- Study notes: this file is the richest example of an aggregate PMU managing multiple hardware PMUs behind one perf device; the split between aggregate and cluster-level state is the main design idea to follow.

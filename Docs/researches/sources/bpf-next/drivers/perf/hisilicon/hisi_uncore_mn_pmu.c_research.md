# Research: sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_mn_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_mn_pmu.c`
Adds a newer HiSilicon MN PMU with four counters and a special “dynamic control” flush sequence used when stopping latency-like measurements. Important pieces are the `hisi_mn_pmu_regs` descriptor, `hisi_mn_pmu_counter_flush()` using `readl_poll_timeout_atomic()`, the usual HiSilicon ops table, and a small event table focused on DVM/barrier counts and latencies. Dependencies are the shared uncore framework, property-based topology discovery, MMIO/IRQ, and a dynamically allocated CPU hotplug state managed with devm cleanup actions. Integration role: probe initializes the common `hisi_pmu`, registers CPU hotplug and perf PMU with managed teardown, and names instances from `scl_id/index_id`. Risks/study notes: stop path correctness depends on the flush completing within `HISI_MN_TIMEOUT_US`; this driver intentionally suppresses bind/unbind because forced unbind during sampling is unsafe.

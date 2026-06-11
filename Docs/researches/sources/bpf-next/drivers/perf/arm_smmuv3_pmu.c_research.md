# Research: sources/bpf-next/drivers/perf/arm_smmuv3_pmu.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_smmuv3_pmu.c`
- Purpose: perf PMU for SMMUv3 PMCG blocks, exposing non-CPU SMMU events with optional StreamID filtering. It supports counting only, not task mode or sampling.
- Important symbols/config: `struct smmu_pmu` holds MMIO bases, used counters, supported events, IRQ, preferred CPU, IIDR/options, and `global_filter`; event ABI is `event` in `config` plus `filter_stream_id`, `filter_span`, `filter_enable` in `config1`; `smmu_pmu_apply_event_filter()` enforces global-vs-per-counter filter semantics from `SMMU_PMCG_CFGR_SID_FILTER_TYPE`.
- Dependencies/integration: uses MMIO register programming (`EVCNTR`, `EVTYPER`, `SMR`, IRQ/MSI config), perf core callbacks, CPU hotplug migration via `perf_pmu_migrate_context()`, and ACPI IORT model data for HiSilicon quirks.
- Risks/study notes: quirk path for HIP08/HIP09 rewrites filters on enable and hard-disables counters with invalid event types; overflow handling just reloads period and updates counts, with no sampling path; grouping requires identical PMU and compatible global filter parameters, so userspace group behavior can fail with `-EAGAIN/-EINVAL` in non-obvious ways.

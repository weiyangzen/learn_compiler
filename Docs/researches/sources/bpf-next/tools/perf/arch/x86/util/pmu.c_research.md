# Research: sources/bpf-next/tools/perf/arch/x86/util/pmu.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/pmu.c`
- Purpose: x86 PMU arch hook that marks PT/BTS as auxtrace-capable, selects memory-event tables, and adjusts Granite Rapids uncore cpumasks for SNC topology.
- Important symbols/configuration: `perf_pmu__arch_init()`, Granite Rapids detection (`x86__is_intel_graniterapids()`), SNC helpers (`snc_nodes_per_l3_cache()`, `uncore_cha_snc()`, `uncore_imc_snc()`, `gnr_uncore_cha_imc_adjust_cpumask_for_snc()`), and AMD `ldlat` handling.
- Dependencies/integration/risks: heavily sysfs- and topology-dependent; cpumask adjustment caches derived maps globally and mutates `pmu->cpus`, so study the lifetime/reference-counting path and edge cases when topology files are missing or unexpected.

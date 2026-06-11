# Research: sources/bpf-next/drivers/perf/hisilicon/Makefile

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/Makefile`
Maps config symbols to object lists. `CONFIG_HISI_PMU` pulls in a shared uncore framework object plus multiple block-specific PMUs (`l3c`, `hha`, `ddrc`, `sllc`, `pa`, `cpa`, `uc`, `noc`, `mn`), while `CONFIG_HISI_PCIE_PMU` and `CONFIG_HNS3_PMU` each build a single driver. Integration role is important because most HiSilicon uncore drivers in this subset depend on a non-visible common implementation in `hisi_uncore_pmu.o` and shared header macros/helpers. Study note: this file shows the family structure and confirms that the per-block sources are thin specializations over a common framework.

# Research: sources/bpf-next/drivers/pmdomain/tegra/powergate-bpmp.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/tegra/powergate-bpmp.c`
Purpose: runtime discovery and registration of Tegra power domains exposed through the BPMP firmware MRQ_PG ABI. Important symbols: `tegra_bpmp_powergate_{set,get}_state()`, `tegra_bpmp_powergate_get_max_id()`, `tegra_bpmp_powergate_get_name()`, `tegra_powergate_add()`, and `tegra_powergate_xlate()` which maps DT args by BPMP powergate ID instead of array index. Dependencies/integration: relies on `soc/tegra/bpmp.h` and `bpmp-abi.h`, populates `bpmp->genpd`, and is entered through `tegra_bpmp_init_powergates()`. Risks/study notes: `tegra_bpmp_powergate_get_state()` collapses transport failures to `PG_STATE_OFF`, so initialization can misclassify a powered domain as off; names are heap-duplicated and explicitly freed on remove.

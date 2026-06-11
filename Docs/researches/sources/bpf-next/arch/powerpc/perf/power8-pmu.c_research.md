# Research: sources/bpf-next/arch/powerpc/perf/power8-pmu.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power8-pmu.c`
Purpose: POWER8 PMU registration and perf integration built on shared ISA 2.07 helpers, plus POWER8-specific event alternatives and BHRB filtering.
Key symbols/config: imports event enum from `power8-events-list.h`, defines MMCRA BHRB/IFM bits, documents full raw-event encoding layout, `power8_get_alternatives()`, `power8_bhrb_filter_map()`, `power8_config_bhrb()`, `power8_pmu`.
Dependencies/integration: leans on `isa207-common.h` for constraint/MMCR/mem-data logic, exposes `isa207_pmu_format_group`, generic/cache sysfs event attributes, and enables EBB via `cpu_user_features2`.
Risks/study notes: most heavy lifting is shared, so POWER8-specific behavior is concentrated in alternatives and branch-history filtering; unsupported branch sample filters return `-1`, and PMAO bug handling is only informational here.

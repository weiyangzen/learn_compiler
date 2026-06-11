# Research: sources/bpf-next/arch/powerpc/platforms/pseries/pseries_energy.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/pseries_energy.c`
- Purpose: exports hypervisor energy-management hints via sysfs for CPU activate/deactivate recommendations.
- Key symbols/config: `cpu_to_drc_index()` and `drc_index_to_cpu()` translate between logical CPUs and DRC indexes using `/cpus` OF properties; `get_best_energy_list()` and `get_best_energy_data()` issue `H_BEST_ENERGY` in two flag modes to build global and per-CPU hints.
- Dependencies/integration/risk: depends on `FW_FEATURE_BEST_ENERGY`, OF DRC metadata, CPU topology helpers, and per-CPU sysfs device creation. Risks/study notes: parsing `/cpus` properties has legacy and modern branches; global hint list filters based on online state; cleanup assumes creation succeeded for all CPUs once `sysfs_entries` is set.

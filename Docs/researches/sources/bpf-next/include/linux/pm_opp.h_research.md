# Research: sources/bpf-next/include/linux/pm_opp.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pm_opp.h`
Declares the Operating Performance Point framework API: OPP descriptors (`dev_pm_opp_supply`, `dev_pm_opp_data`, `dev_pm_opp_key`), per-device config (`dev_pm_opp_config`), lookup/change helpers, notifier hooks, DT loaders, cpufreq integration, and scoped cleanup helpers (`DEFINE_FREE`). Dependencies include device/clock/regulator, energy model, notifier, cpumask, OF, and cpufreq; `CONFIG_PM_OPP`, `CONFIG_OF`, and `CONFIG_CPU_FREQ` gate most behavior. Integration role is to let drivers describe, query, and switch voltage/frequency/performance states in concert with regulators, clocks, genpd, and energy-model registration; main risks are lifetime/refcount mistakes on `dev_pm_opp`/`opp_table`, mismatched required-OPP topology, and assuming stubbed-out success on !`CONFIG_PM_OPP`.

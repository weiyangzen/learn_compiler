# Research: sources/bpf-next/drivers/cpuidle/Kconfig

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/Kconfig`
Purpose: Kconfig surface for the cpuidle framework, governors, DT idle support, architecture submenus, and haltpoll integration. Important configuration: `CPU_IDLE`, `CPU_IDLE_GOV_*`, `DT_IDLE_STATES`, `DT_IDLE_GENPD`, `HALTPOLL_CPUIDLE`, and `ARCH_NEEDS_CPU_IDLE_COUPLED`. Integration/risk: governor defaults are conditional on tick mode and `CPU_IDLE_GOV_TEO`; `HALTPOLL_CPUIDLE` selects the haltpoll governor automatically for KVM guests. Study note: this file is the control plane for many later source files, especially coupled idle, DT parsing, and PSCI/genpd paths.

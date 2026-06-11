# Research: sources/bpf-next/drivers/cpuidle/cpuidle-psci-domain.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-psci-domain.c`
Purpose: builds generic PM domains for CPU topology from DT idle state nodes when using PSCI, enabling hierarchical domain power management. Important symbols: `psci_pd_provider`, `psci_pd_init()`, `psci_pd_power_off()`, `psci_pd_remove()`, and `psci_cpuidle_domain_probe()`. Integration/risk: depends on DT child nodes with `#power-domain-cells`, `dt_idle_pd_*` helpers, and whether PSCI OSI mode is available; if topology or provider setup fails it tears everything down. Study note: this is not a cpuidle driver itself, but infrastructure that lets `cpuidle-psci.c` coordinate CPU idle with genpd hierarchy.

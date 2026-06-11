# Research: sources/bpf-next/drivers/cpuidle/cpuidle-psci.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-psci.c`
Purpose: generic PSCI cpuidle driver that registers per-CPU DT-defined idle states, optionally integrates with hierarchical CPU power domains/genpd, and supports s2idle/system suspend paths. Important symbols: per-CPU `psci_cpuidle_data`, per-CPU `psci_domain_state`, `__psci_enter_domain_idle_state()`, `psci_dt_parse_state_node()`, `psci_dt_cpu_init_topology()`, and `psci_idle_init_cpu()`. Integration/risk: depends on PSCI `cpu_suspend`, DT `arm,psci-suspend-param`, optional genpd attachment via `dt_idle_attach_cpu()`, syscore/cpuhp handling, and per-CPU driver registration; the main complexity risk is the interaction between runtime PM, syscore suspend, and domain state override bookkeeping. Study note: this is the main modern ARM cpuidle path and ties together DT state parsing, PSCI calls, and the optional domain layer from `cpuidle-psci-domain.c`.

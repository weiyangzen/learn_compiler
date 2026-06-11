# Research: sources/bpf-next/drivers/cpuidle/cpuidle-psci.h

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-psci.h`
Purpose: tiny shared header for PSCI cpuidle/domain integration. Important symbols: `psci_set_domain_state()` and `psci_dt_parse_state_node()`. Integration/risk: it exists to keep the domain helper and the main PSCI driver loosely coupled; API changes here ripple across both files. Study note: no policy lives here, only cross-file linkage.

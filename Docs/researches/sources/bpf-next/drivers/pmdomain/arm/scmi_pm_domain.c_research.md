# Research: sources/bpf-next/drivers/pmdomain/arm/scmi_pm_domain.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/arm/scmi_pm_domain.c`
Purpose: SCMI generic power-domain provider. Important symbols: global `power_ops`, `struct scmi_pm_domain`, helper `scmi_pd_power`, on/off callbacks, and probe/remove functions. Dependencies: SCMI POWER protocol, OF genpd provider APIs, and generic PM domains. Integration role: enumerates SCMI power domains, mirrors current firmware state into genpd initial state, registers an explicit “on” request back to firmware for already-on domains so OSPM ownership is tracked, then publishes a onecell provider. Risks: `power_ops` is a global rather than per-device pointer; failed `state_get` calls leave holes in the `domains[]` array but `num_domains` still counts them; there is no `.remove` skip before `of_genpd_del_provider(np)`. Study notes: compared with the performance-domain driver, this one directly toggles binary power state and marks domains with `GENPD_FLAG_ACTIVE_WAKEUP`.

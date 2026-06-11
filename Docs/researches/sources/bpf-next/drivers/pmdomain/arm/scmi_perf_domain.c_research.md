# Research: sources/bpf-next/drivers/pmdomain/arm/scmi_perf_domain.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/arm/scmi_perf_domain.c`
Purpose: SCMI performance-domain provider that exposes firmware performance levels through genpd and dynamically installs OPP tables for attached devices. Important symbols: `struct scmi_perf_domain`, `scmi_pd_set_perf_state`, `scmi_pd_attach_dev`, `scmi_pd_detach_dev`, and `scmi_perf_domain_probe/remove`. Dependencies: SCMI PERF protocol ops (`level_set`, `info_get`, `device_opps_add`), PM OPP core, genpd provider APIs, and OF power-domain provider binding. Integration role: when the SCMI device’s OF node is also a power-domain provider, probe enumerates performance domains, creates always-on genpds flagged with firmware OPP support, and lets consumers attach to gain dynamic OPP tables from firmware. Risks: domains with `!set_perf` are still exposed but act as inert containers; provider registration failure requires manually removing previously initialized genpds; warnings are used instead of hard failures for OPP-add problems. Study notes: this file is about performance-state mediation, not power gating; the `set_performance_state` genpd hook is the main feature.

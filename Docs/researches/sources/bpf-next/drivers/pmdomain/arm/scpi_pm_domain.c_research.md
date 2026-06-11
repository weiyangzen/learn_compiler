# Research: sources/bpf-next/drivers/pmdomain/arm/scpi_pm_domain.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/arm/scpi_pm_domain.c`
Purpose: legacy SCPI-based generic power-domain provider. Important symbols: `struct scpi_pm_domain`, firmware-state enum with hardcoded ON/OFF values, `scpi_pd_power`, and `scpi_pm_domain_probe`. Dependencies: SCPI firmware ops (`device_set_power_state`, `device_get_power_state`), OF `num-domains` property, and genpd onecell registration. Integration role: allocates a fixed count of domains from DT, names them as `"<node>.<index>"`, and exposes simple on/off callbacks through genpd. Risks: power-state values are explicitly noted as non-standard and hardcoded here; probe assumes all domains are off at boot for refcounting even if firmware enabled some; there is no remove path. Study notes: this is a thin compatibility layer around older firmware protocols, much simpler than the SCMI equivalents.

# Research: sources/bpf-next/drivers/pmdomain/actions/owl-sps.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/actions/owl-sps.c`
Purpose: generic power-domain provider for Actions Semi SPS controllers across S500/S700/S900 SoCs. Important symbols: domain description structs (`owl_sps_domain_info`, `owl_sps_info`, `owl_sps_domain`), power callbacks `owl_sps_power_on/off`, probe path `owl_sps_probe`, SoC-specific domain tables (`s500_sps_domains`, etc.), and `postcore_initcall(owl_sps_init)`. Dependencies: device-tree match data, OF MMIO mapping, genpd provider registration, and the helper `owl_sps_set_pg`. Integration role: maps a single MMIO block into a onecell genpd provider, creates one `generic_pm_domain` per described power-gate, and publishes them to DT consumers. Risks: S700/S900 tables leave `ack_bit` unset, so `owl_sps_set_power()` uses `BIT(0)` unless the binding/data intentionally encode that behavior elsewhere; probe has no remove path, reflecting builtin/early-init expectations. Study notes: compare the SoC tables carefully; S500 includes ack bits and always-on CPU domains, while later tables are sparser.

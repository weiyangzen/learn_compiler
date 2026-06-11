# Research: sources/bpf-next/drivers/pmdomain/st/ste-ux500-pm-domain.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/st/ste-ux500-pm-domain.c`
Purpose: minimal ST-Ericsson UX500 genpd provider exposing a static VAPE domain array to DT clients. Important symbols: stub power callbacks `pd_power_on()`/`pd_power_off()`, static domain `ux500_pm_domain_vape`, `ux500_pm_domains[]`, and `ux500_pm_domains_probe()`. Dependencies/integration: depends on `dt-bindings/arm/ux500_pm_domains.h`, registers a onecell provider for compatible `"stericsson,ux500-pm-domains"`, and initializes each static domain with `pm_genpd_init()`. Risks/study notes: actual regulator gating is not implemented here; comments explicitly push context save/restore and effective power handling into attached drivers/subsystems.

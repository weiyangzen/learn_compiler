# Research: sources/bpf-next/drivers/pmdomain/renesas/rmobile-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/rmobile-sysc.c`
Purpose: older Renesas Mobile/ux-style hierarchical PM-domain builder that discovers `pm-domains` nodes from DT and creates generic PM domains dynamically. Important symbols: `struct rmobile_pm_domain`, power handlers `rmobile_pd_power_down()`/`__rmobile_pd_power_up()`, special-domain classification (`PD_CPU`, `PD_CONSOLE`, `PD_DEBUG`, `PD_MEMCTL`), `get_special_pds()`, recursive `rmobile_add_pm_domains()`, and `postcore_initcall(rmobile_init_pm_domains)`. Dependencies/integration: uses DT child hierarchy rather than per-SoC static tables, CPG MSTP PM clock attach, console state, special compatible matching, and generic PM-domain providers per child node. Risks/study notes: actual regulator gating is implicit in register writes only; special-domain classification by scanning other DT nodes is unusual and central to understanding why some domains become always-on.

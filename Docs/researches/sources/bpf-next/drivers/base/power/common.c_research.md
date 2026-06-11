# Research: sources/bpf-next/drivers/base/power/common.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/common.c`
- Purpose: shared PM helpers for per-device PM subsystem data and PM-domain attach/detach flows.
- Important symbols/config: `dev_pm_get_subsys_data()/put_subsys_data()`, `dev_pm_domain_attach()`, `dev_pm_domain_attach_by_id()/by_name()`, `dev_pm_domain_attach_list()/detach_list()`, `devm_pm_domain_attach_list()`, `dev_pm_domain_set()`, `dev_pm_domain_set_performance_state()`.
- Dependencies/integration: bridges driver core with ACPI PM domains, generic power domains (`genpd`), device links, and required-OPP configuration. `pm_clk_init()` is triggered when new `pm_subsys_data` is created.
- Risks: only one direct `dev->pm_domain` is allowed, so multi-domain cases create virtual devices. Attach-list rollback is nontrivial because it must clear OPP config, delete links, and detach each PD device in reverse on failure.
- Study notes: this file is the policy layer above backend PM-domain providers; read it with `include/linux/pm_domain.h` and OPP APIs.

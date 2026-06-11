# Research: sources/bpf-next/drivers/opp/of.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/opp/of.c`
- Purpose: devicetree-backed OPP parser/loader for the generic OPP core. It supports legacy `operating-points` v1 and `operating-points-v2`, required OPP relationships, interconnect bandwidth metadata, CPU helpers, and Energy Model registration.
- Important symbols/config: `lazy_opp_tables` tracks OPP tables whose `required-opps` cannot be resolved immediately; `_of_init_opp_table()` seeds table-wide DT state (`clock-latency`, `voltage-tolerance`, `opp-shared`, `#power-domain-cells`); `_opp_add_static_v2()` parses per-OPP keys (`opp-hz`, `opp-peak-kBps`, `opp-avg-kBps`, `opp-level`, `opp-supported-hw`, supply properties, `opp-suspend`, `turbo-mode`).
- Dependencies: relies on internal OPP core state from `opp.h` (`opp_tables`, `opp_table_lock`, `_opp_add`, `_opp_remove_all_static`, `_required_opps_available`), OF APIs, interconnect APIs, notifier chains, CPU helpers, and Energy Model APIs.
- Integration role: this is the bridge between DT descriptions and runtime OPP tables. Public exports such as `dev_pm_opp_of_add_table*()`, `dev_pm_opp_of_find_icc_paths()`, `dev_pm_opp_of_register_em()`, `of_get_required_opp_performance_state()` are the entry points used by drivers and PM subsystems.
- Risks: lazy required-OPP linking means tables can exist transiently with unresolved dependencies; `_read_rate()` truncates 64-bit DT frequencies into `unsigned long` and warns for >4.29 GHz on 32-bit; DT schema mismatches produce partial table teardown; `dev_pm_opp_of_find_icc_paths()` silently treats empty OPP tables as valid corner cases.
- Study notes: follow the lifecycle `_of_init_opp_table()` -> `_of_add_table_indexed()` -> `_of_add_opp_table_v2()/v1()` -> `_opp_add_static_v2()` -> notifier/EM registration. Required-OPP handling is split between table discovery and per-OPP linking.

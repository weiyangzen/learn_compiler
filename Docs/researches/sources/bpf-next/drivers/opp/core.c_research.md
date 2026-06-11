# Research: sources/bpf-next/drivers/opp/core.c

Source group: `group-002941-230897087934`
Grouped report: `Docs/researches/groups/group-002941-230897087934_research.md`

## `sources/bpf-next/drivers/opp/core.c`
Purpose: main OPP framework implementation. It owns OPP table lifetime, per-device association, OPP lookup APIs, configuration APIs, transition sequencing, notifier delivery, and cleanup.

Important symbols/configuration:
- Global state:
  - `LIST_HEAD(opp_tables)` stores all `struct opp_table` instances.
  - `DEFINE_MUTEX(opp_table_lock)` serializes global table management.
  - `opp_tables_busy` prevents duplicate concurrent table creation.
  - `DEFINE_XARRAY_ALLOC1(opp_configs)` tracks `dev_pm_opp_set_config()` tokens.
- Lookup/search APIs:
  - `_find_opp_table*()` locate the table for a device.
  - `dev_pm_opp_find_freq_*`, `dev_pm_opp_find_level_*`, `dev_pm_opp_find_bw_*`, `dev_pm_opp_find_key_exact()` search available/unavailable OPPs.
  - `dev_pm_opp_get_*()` exposes voltage, supplies, power, bandwidth, level, required pstate, suspend freq, transition latency.
- Transition path:
  - `_set_opp()` is the core sequencer.
  - Scaling up order: required OPPs -> PM domain level -> interconnect BW -> regulators -> clocks.
  - Scaling down reverses the sensitive parts after clocks.
  - `dev_pm_opp_set_rate()` finds a ceil OPP for a rounded clock rate; `dev_pm_opp_set_opp()` programs a specific OPP.
- Table/OPP lifetime:
  - `_add_opp_table_indexed()`, `_allocate_opp_table()`, `_add_opp_dev()`, `_opp_table_kref_release()`.
  - `_opp_allocate()`, `_opp_add()`, `_opp_add_v1()`, `_opp_remove_all()`, `_opp_kref_release()`.
- Configuration/resource APIs:
  - `dev_pm_opp_set_config()` batches clock names, regulators, supported-hw, property suffix, required devices, and callbacks.
  - `dev_pm_opp_clear_config()` and `devm_pm_opp_set_config()` release that setup.
- Required-OPP/genpd support:
  - `_set_required_opps()`, `dev_pm_opp_xlate_required_opp()`, `dev_pm_opp_xlate_performance_state()`.

Dependencies:
- Clocks, regulators, PM domains/genpd, interconnect (`icc_set_bw`/path discovery), xarray, notifier chains, and OF-facing helpers hidden behind `opp.h`.
- Cleanup/setup hooks such as `_of_init_opp_table()`, `_of_clear_opp_table()`, `_of_clear_opp()`, `dev_pm_opp_of_find_icc_paths()` come from other OPP source files, not shown here.

Integration role:
- This is the subsystem’s API and state machine layer that drivers and cpufreq/devfreq-style consumers call.
- OF parsing fills `opp_table`/`dev_pm_opp` objects; this file then governs lookup, mutation, and hardware programming order.

Risks:
- Concurrency is nontrivial: global table creation uses `opp_tables_busy` plus lock dropping to avoid wider lock dependencies; misuse elsewhere could race.
- Transition sequencing is carefully ordered around voltage/frequency/performance state. Platform-specific callbacks (`config_clks`, `config_regulators`) must obey those assumptions.
- Shared tables across devices/CPUs mean config setters are effectively one-time initializers; repeated but inconsistent setup can fail or silently reuse old state.
- Duplicate detection in `_opp_is_duplicate()` keys primarily on rates/bandwidth/level and only partially compares voltage when deciding `-EBUSY` vs `-EEXIST`.
- Several APIs silently return `0` when resources are absent (`clk`, regulators, lazy linking incomplete), so callers need to distinguish “not configured” from “success”.

Study notes:
- Read in layers: global table management, search helpers, transition path, config APIs, add/remove paths.
- `_set_opp()` is the critical behavior function.
- `opp_table->lock` protects per-table lists/current OPP; `opp_table_lock` protects the global registry and final table release.

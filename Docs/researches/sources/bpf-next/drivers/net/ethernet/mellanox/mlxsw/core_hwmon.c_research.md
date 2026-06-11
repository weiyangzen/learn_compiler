# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_hwmon.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_hwmon.c`
- Purpose: builds `hwmon` sysfs exposure for Mellanox switch ASIC, fan, module, and gearbox telemetry. It also tracks hot-pluggable line card sensor sets through the linecard event callback API.
- Important symbols: `struct mlxsw_hwmon_dev` is the per-board / per-linecard state container; `struct mlxsw_hwmon_attr` binds a sysfs attribute to a logical sensor index; `mlxsw_hwmon_attr_add()` synthesizes sysfs names and handlers; `mlxsw_hwmon_*_show/store()` translate sysfs reads/writes into register transactions.
- Configuration/layout: hard caps are compiled in with `MLXSW_HWMON_*_MAX_COUNT` and a precomputed `MLXSW_HWMON_ATTR_COUNT`; line cards are stored in a flex-array in `struct mlxsw_hwmon`.
- Dependencies: heavily depends on register helpers from `core.h` / `core_env.h` such as `mlxsw_reg_query()`, `mlxsw_reg_write()`, `mlxsw_reg_mtmp_*`, `mlxsw_reg_mfcr_*`, `mlxsw_reg_mgpir_*`, and `mlxsw_env_module_temp_thresholds_get()`. Uses Linux `hwmon` and sysfs APIs.
- Integration role: initialized by `mlxsw_hwmon_init()`, which probes baseboard sensors/fans/modules/gearboxes, registers one hwmon device named `mlxsw`, and subscribes to `mlxsw_linecards_event_ops` so additional hwmon devices appear for active line cards.
- Risks: attribute count safety depends on the hard maximums matching hardware reality; linecard teardown only resets `attrs_count`, so correctness relies on unregister fully removing old sysfs state; sensor index remapping in `mlxsw_hwmon_get_attr_index()` and gearbox modulo arithmetic is subtle and easy to regress.
- Study notes: module temperatures use different register paths for value vs. fault/threshold data (`MTMP`, `MTBR`, `core_env` thresholds). “Main board sensor 0 is ASIC” numbering is intentionally mirrored onto line cards by seeding `sensor_count = 1` in the linecard activation path.

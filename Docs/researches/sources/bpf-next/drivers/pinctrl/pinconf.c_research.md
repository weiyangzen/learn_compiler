# Research: sources/bpf-next/drivers/pinctrl/pinconf.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinconf.c`
Purpose: core runtime glue for applying, validating, fetching, and debug-printing pin configuration settings in the pinctrl subsystem.

Important symbols/configuration:
- `pinconf_check_ops()` enforces that a driver implements either `.pin_config_set` or `.pin_config_group_set`.
- `pinconf_validate_map()` validates `PIN_MAP_TYPE_CONFIGS_*` map entries before registration.
- `pinconf_map_to_setting()` converts string-based map data into resolved pin/group selectors stored in `struct pinctrl_setting`.
- `pinconf_apply_setting()` dispatches settings to either `.pin_config_set` or `.pin_config_group_set`.
- `pinconf_set_config()` is the direct single-pin helper.
- Under `CONFIG_DEBUG_FS`, `pinconf_show_map()`, `pinconf_show_setting()`, and per-device debugfs initialization expose current config state.

Dependencies/integration:
- Consumes driver-provided `struct pinconf_ops` from `pctldev->desc->confops`.
- Uses core helpers like `get_pinctrl_dev_from_devname()`, `pin_get_from_name()`, and `pinctrl_get_group_selector()`.
- The generic debug path calls back into `pinconf_generic_dump_pins()` if the driver marked itself generic.

Risks:
- `pinconf_apply_setting()` aborts on first driver error; there is no rollback for multi-stage state transitions higher up.
- `pinconf_group_get()` locks `pctldev->mutex`, but single-pin `pin_config_get_for_pin()` leaves locking to caller/driver.
- `pinconf_free_setting()` is intentionally empty, so ownership of config arrays stays elsewhere; misuse would be easy if future callers assume deep ownership.

Study notes:
- This file is the bridge between board/machine pinctrl maps and live driver callbacks.
- Debugfs output is only as meaningful as the driver’s optional `pin_config_config_dbg_show()` / `pin_config_dbg_show()` implementations.

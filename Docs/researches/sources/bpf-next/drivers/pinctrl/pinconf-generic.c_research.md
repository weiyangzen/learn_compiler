# Research: sources/bpf-next/drivers/pinctrl/pinconf-generic.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinconf-generic.c`
Purpose: generic pinconf core for two areas guarded by config options: debugfs pretty-printing of generic/custom pin configuration, and firmware/DT parsing of generic pinconf and packed `pinmux` properties.

Important symbols/configuration:
- `conf_items[]` under `CONFIG_DEBUG_FS` maps `PIN_CONFIG_*` enums to display strings/units for dumps.
- `dt_params[]` under `CONFIG_OF` maps firmware property names like `"bias-pull-up"` or `"drive-strength"` to generic `PIN_CONFIG_*` values and default arguments.
- `parse_fw_cfg()` is the central parser: reads fwnode properties, packs them with `pinconf_to_config_packed()`, and performs conflict checks for mutually exclusive bias/drive settings.
- Exported helpers: `pinconf_generic_parse_dt_pinmux()`, `pinconf_generic_parse_dt_config()`, `pinconf_generic_dt_subnode_to_map()`, `pinconf_generic_dt_node_to_map()`, `pinconf_generic_dt_free_map()`.

Dependencies/integration:
- Sits between firmware descriptions and pinctrl drivers that expose `struct pinctrl_desc` plus optional `custom_params` / `custom_conf_items`.
- Uses core pinconf accessors from `pinconf.c` (`pin_config_get_for_pin()`, `pin_config_group_get()`), OF/fwnode property APIs, and `pinctrl-utils` map builders.
- Drivers with `.confops->is_generic = true` rely on this for DT parsing and for debugfs dumps without custom decode code.

Risks:
- `bitmap_zalloc(count, GFP_KERNEL)` result is not checked before bit operations.
- Conflict tracking assumes generic params fit within a bitmap indexed by `par->param`; the `par->param <= count` check is a tight coupling between enum values and table size.
- Conflict detections for drive strength / bias / drive mode only log errors; most cases do not fail parsing, so contradictory DT may still produce configs.
- `pinconf_generic_parse_dt_pinmux()` hardcodes an 8-bit mux + upper-bit pin ID packing scheme from `"pinmux"`.

Study notes:
- This file is the reusable DT/debugfs layer many pinctrl drivers hook via helper `dt_node_to_map` callbacks.
- The debug path appends driver-specific custom config items after the generic table, so custom decode stays pluggable.

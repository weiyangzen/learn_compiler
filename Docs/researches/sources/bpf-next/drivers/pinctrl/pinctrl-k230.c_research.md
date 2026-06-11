# Research: sources/bpf-next/drivers/pinctrl/pinctrl-k230.c

Source group: `group-003019-b02bb18d911c`
Grouped report: `Docs/researches/groups/group-003019-b02bb18d911c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-k230.c`
- Purpose: DT-driven pinctrl driver for Canaan K230. Unlike K210’s fixed function catalog, this driver builds groups/functions dynamically from the device tree.
- Important symbols/config:
  - `K230_PC_*` and `K230_SHIFT_*` define the per-pin register format: Schmitt, drive strength, pull bias, output/input enable, power source (`MSC`), slew, mux select (`SEL`).
  - `struct k230_pin_group` holds runtime-parsed group name, pin list, and per-pin `struct k230_pin_conf` entries.
  - `struct k230_pmx_func` holds runtime-parsed function name plus its groups and `group_idx` backreferences.
  - `k230_pins[]` is a static 64-pin descriptor array; actual mux topology comes from DT `pinmux` properties under function/group nodes.
- Dependencies/integration:
  - Uses pinctrl generic interfaces, `regmap` over MMIO, OF parsing, and module-platform-driver registration.
  - `k230_pinctrl_probe()` maps MMIO, creates the regmap, parses DT into `info->functions`/`info->groups`, then registers the pinctrl provider.
- Core behavior:
  - `k230_pinctrl_parse_dt()` counts child functions/groups, allocates runtime tables, and parses each group’s `pinmux` list. Each cell encodes `pin = mux_data >> 8`, `func = mux_data & 0xff`.
  - `k230_set_mux()` programs each pin’s `K230_PC_SEL` field from the group’s stored `func` and stores the chosen group in `k230_pins[pins[cnt]].drv_data` for debug display.
  - `k230_dt_node_to_map()` converts a function node into one mux map per group plus one pin-config map per pin, reusing config arrays parsed earlier.
  - Pinconf get/set expose drive, bias, OE/IE, power source, slew, and Schmitt directly from/to the per-pin register.
- Risks / notable visible issues:
  - `k230_pinctrl_parse_functions()` uses `static unsigned int idx, i;` for parsing state. Static locals here are shared across calls/probes and are not reset, which can corrupt parsing if multiple devices ever probe or reprobe.
  - `k230_dt_node_to_map()` assumes the DT node name is a function name (`k230_name_to_funtion(info, np_config->name)`); the binding is therefore naming-sensitive.
  - `PIN_CONFIG_BIAS_PULL_UP` and `PULL_DOWN` set bits but do not clear the opposite bias bit first; mutually exclusive bias state depends on caller discipline.
  - `k230_pinconf_set_param()` accepts raw drive-strength bitfield values, not physical units, so DT/userspace must know hardware encoding.
- Study notes:
  - This driver’s main idea is runtime topology from DT rather than large in-driver SoC tables.
  - The parse path (`child_count` -> `parse_functions` -> `parse_groups`) is the key to understanding both mux registration and later DT map generation.

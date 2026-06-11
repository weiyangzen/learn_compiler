# Research: sources/bpf-next/drivers/pinctrl/pinctrl-generic.c

Source group: `group-003018-4fe8aea6aa0e`
Grouped report: `Docs/researches/groups/group-003018-4fe8aea6aa0e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-generic.c`
- Purpose: Generic helper for platforms that define pins/groups/functions in devicetree instead of hardcoding them in the driver. It creates runtime groups/functions and produces pinctrl maps from DT.
- Important symbols/config:
  - `pinctrl_generic_pins_function_dt_subnode_to_map()` parses one DT node containing `pins` and `function`, creates a synthetic group name (`"%pOFn.%pOFn"`), adds a mux map, registers the group with `pinctrl_generic_add_group()`, and optionally adds config maps from generic pinconf properties.
  - `pinctrl_generic_pins_function_dt_node_to_map()` handles two shapes:
    - a direct node containing `pins`
    - a parent node whose available children each describe a group
  - The function name registered with `pinmux_generic_add_function()` is always `np->name` of the top-level node being processed.
- Dependencies/integration:
  - Depends on pinctrl core, generic pinconf parsing (`pinconf_generic_parse_dt_config()`), generic pin/group registration, and `pinctrl-utils` map allocation helpers.
  - Exported via `EXPORT_SYMBOL_GPL`, so other pinctrl drivers can wire this helper into their `.dt_node_to_map` op.
- Risks:
  - The code reads `"function"` inside the per-pin loop with `of_property_read_string()`, so all entries in the `functions[]` array come from the same scalar property. That is consistent with the visible API shape, but the per-pin array allocation may be surprising.
  - Runtime group/function names are derived from DT node names, so DT naming becomes part of the lookup surface.
  - On partial failure after adding a group/function, this file explicitly frees maps/config buffers, but no explicit runtime group rollback is visible here.
- Study notes:
  - The helper is for dynamic topology creation, unlike `pinconf_generic_dt_node_to_map_*()` helpers that assume driver-defined groups/functions already exist.
  - Single-node mode creates one group and one function; parent mode creates multiple groups under one function.
  - `reserve = 1` per map addition reflects the helper’s incremental pattern: first mux map, then optional config map.

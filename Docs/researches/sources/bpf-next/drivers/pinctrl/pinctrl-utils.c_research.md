# Research: sources/bpf-next/drivers/pinctrl/pinctrl-utils.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-utils.c`
- Purpose: shared helper routines for drivers that build `struct pinctrl_map` and config arrays dynamically, especially DT-driven map generation.
- Important symbols: `pinctrl_utils_reserve_map()`, `pinctrl_utils_add_map_mux()`, `pinctrl_utils_add_map_configs()`, `pinctrl_utils_add_config()`, `pinctrl_utils_free_map()`.
- Behavior: reservation helpers grow arrays with `krealloc_array()`/`krealloc()`, zero new slots, duplicate config arrays with `kmemdup_array()`, and free only config payloads for config map entries.
- Dependencies: pinctrl core types, kernel allocators, device logging through `pctldev->dev`.
- Integration role: used by drivers that translate firmware/DT nodes into mux/config maps; pairs naturally with `pinconf_generic_dt_node_to_map_*` style helpers.
- Risks: functions assume caller tracks `reserved_maps`/`num_maps` correctly; `WARN_ON(*num_maps == *reserved_maps)` guards logic but still returns `-ENOSPC`. `pctldev` is only used for diagnostics, not synchronization.
- Study notes: utility code is intentionally minimal and ABI-stable; ownership model is “caller builds map, caller later passes to `pinctrl_utils_free_map()`”.

# Research: sources/bpf-next/include/linux/pinctrl/machine.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pinctrl/machine.h`
- Purpose: board/machine mapping API for declaring pinctrl state mappings outside DT-driven discovery.
- Important symbols/config: `enum pinctrl_map_type`; `struct pinctrl_map_mux`, `struct pinctrl_map_configs`, `struct pinctrl_map`; many convenience macros like `PIN_MAP_MUX_GROUP_*` and `PIN_MAP_CONFIGS_*`; registration APIs `pinctrl_register_mappings()` and devm variant.
- Dependencies/integration: lets machine code associate device names, controller names, mux groups, and config arrays with named pinctrl states.
- Risks/study notes: mappings are string-keyed (`dev_name`, `ctrl_dev_name`, state names), so refactoring names can silently break lookup. The macros compute `num_configs` with `ARRAY_SIZE`, so they assume true arrays, not pointers.

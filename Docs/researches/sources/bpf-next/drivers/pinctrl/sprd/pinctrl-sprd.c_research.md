# Research: sources/bpf-next/drivers/pinctrl/sprd/pinctrl-sprd.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/sprd/pinctrl-sprd.c`
- Shared Spreadtrum pinctrl implementation covering pinctrl ops, pinmux, pinconf, DT parsing, and common probe/remove/shutdown paths.
- Core data structures are `struct sprd_pin`, `sprd_pin_group`, `sprd_pinctrl_soc_info`, and `sprd_pinctrl`. The driver converts SoC tables (`struct sprd_pins_info`) into runtime pin records with computed MMIO addresses.
- Register model is split by pin type. `GLOBAL_CTRL_PIN` uses packed bitfields inside shared control registers; `COMMON_PIN` and `MISC_PIN` use full per-pad registers with fixed meanings for mux, sleep, bias, drive strength, and Schmitt trigger bits.
- Important paths:
  - `sprd_dt_node_to_map()` maps DT child nodes to mux/config maps using group names equal to node names.
  - `sprd_pmx_set_mux()` writes function select bits only for `COMMON_PIN` members in a group.
  - `sprd_pinconf_get()` and `sprd_pinconf_set()` expose generic pinconf plus custom params `sprd,control` and `sprd,sleep-mode`.
  - `sprd_pinctrl_parse_dt()` flattens one level of child/sub-child groups from the controller node.
  - `sprd_pinctrl_add_pins()` computes MMIO addresses using fixed offsets `0x20` and `0x4020`.
- Integration role: this is the reusable backend used by SoC files like SC9860. It registers a `pinctrl_desc`, exports probe/remove/shutdown helpers, and relies on generic Linux pinctrl/pinmux/pinconf utilities.
- Risks:
  - Pin lookups are linear scans by name/id; fine for static tables but not optimized.
  - `sprd_pinctrl_parse_groups()` ignores unresolved pin names instead of failing, which can leave partially initialized groups.
  - `sprd_pinconf_drive()` only recognizes specific mA values; unsupported values silently map to `0`, while `sprd_pinconf_set()` merely bounds-checks `2..60`.
  - `sprd_pinctrl_parse_dt()` only handles parent and one nested child level.
- Study notes: the critical contract is between table order in SoC files and address derivation here. Also note shutdown behavior: it looks up a `"shutdown"` pinctrl state and selects it if present.

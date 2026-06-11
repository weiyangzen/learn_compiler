# Research: sources/bpf-next/drivers/pinctrl/devicetree.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/devicetree.c`
Handles DT-to-pinctrl translation by parsing `pinctrl-N` and `pinctrl-names`, resolving phandles to controller nodes, asking controller `pctlops->dt_node_to_map()` callbacks for maps, registering those maps, and freeing them later via `pinctrl_dt_free_maps()`. Important helper paths are `dt_to_map_one_config()`, `dt_remember_or_free_map()`, `dt_remember_dummy_state()`, and the exported argument parsers `pinctrl_count_index_with_args()` / `pinctrl_parse_index_with_args()`; risks are deferred probe behavior when controllers are absent, dependence on controller-specific `dt_node_to_map()` correctness, and lifetime coupling through copied `dev_name` strings and `of_node_get/put`.

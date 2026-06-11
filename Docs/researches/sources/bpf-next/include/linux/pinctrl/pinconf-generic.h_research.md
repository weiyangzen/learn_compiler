# Research: sources/bpf-next/include/linux/pinctrl/pinconf-generic.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/pinctrl/pinconf-generic.h`
Defines the generic pin configuration ABI used by pinctrl drivers and DT parsers. Core symbols are `enum pin_config_param`, the 8-bit/24-bit packed format helpers (`PIN_CONF_PACKED`, `pinconf_to_config_*`), printable metadata structs (`pin_config_item`, `pinconf_generic_params`), and DT mapping entry points like `pinconf_generic_dt_node_to_map*()`. It depends on pinctrl map types from `linux/pinctrl/machine.h`; integration risk is silent truncation because config arguments are packed into 24 bits, plus driver-specific interpretation of many non-SI/custom arguments.

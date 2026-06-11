# Research: sources/bpf-next/drivers/pinctrl/core.h

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/core.h`
Declares the pinctrl core’s private structs: `pinctrl_dev`, `pinctrl`, `pinctrl_state`, `pinctrl_setting`, `pin_desc`, `pinctrl_maps`, plus optional generic group support and helpers like `pin_desc_get()` and `for_each_pin_map`. This header is the in-kernel ABI between `core.c`, DT parsing, pinmux/pinconf helpers, and controller drivers; study it first if you need the ownership model, because it explains where registered pins, groups, hog states, GPIO ranges, and active settings are stored.

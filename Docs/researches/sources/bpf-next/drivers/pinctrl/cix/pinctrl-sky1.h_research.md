# Research: sources/bpf-next/drivers/pinctrl/cix/pinctrl-sky1.h

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/cix/pinctrl-sky1.h`
Provides the private data model for the Sky1 driver: `sky1_pinctrl_group`, `sky1_pin_desc`, `sky1_pinctrl_soc_info`, the `SKY_PINFUNCTION()` helper, and runtime state in `struct sky1_pinctrl`. Its main dependency is the generic pinctrl core (`pinctrl_pin_desc`, `pinctrl_dev`, `platform_device`), and the header establishes the contract that the C file supplies pin/function tables while `sky1_base_pinctrl_probe()` consumes them; study the `func_group`/`nfunc` pairing because it is the only visible representation of function multiplexing here.

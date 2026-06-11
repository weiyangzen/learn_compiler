# Research: sources/bpf-next/drivers/pinctrl/sunplus/sppctl.c

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/sunplus/sppctl.c`
- Purpose: main Sunplus SP7021 pinctrl/GPIO implementation. This file owns register programming, GPIO operations, DT parsing, group/function enumeration, and probe-time subsystem registration.
- Important symbols/configuration: `struct sppctl_gpio_chip` wraps MMIO bases plus `gpio_chip`; the `sppctl_*_readl/writel` helpers abstract FIRST, MASTER, OE, OUT, IN, inversion, and open-drain banks; `sppctl_func_set()` programs fully-pinmux routing while `sppctl_gmx_set()` handles grouped mux fields in MOON registers.
- GPIO and pinconf path: `sppctl_first_master_set()` switches a pin among mux, GPIO, and IOP modes; GPIO ops implement direction, get/set, inversion, and open-drain; `sppctl_pin_config_set()` also accepts custom packed flags such as `SPPCTL_PCTL_L_OUT`, `SPPCTL_PCTL_L_INV`, and the sentinel `SPPCTL_IOP_CONFIGS`.
- Pinctrl/pinmux path: `sppctl_get_function_*`, `sppctl_get_group_*`, and `sppctl_set_mux()` use the extern tables from `sppctl_sp7021.o`; `strict = true` prevents simultaneous GPIO/peripheral ownership; `sppctl_group_groups()` builds one unified group namespace of GPIO pins plus group-pinmux groups.
- DT integration: `sppctl_dt_node_to_map()` parses `sunplus,pins`, optional standard `function`/`groups`, and vendor property `sunplus,zerofunc`; `sppctl_probe()` maps named resources (`moon2`, `gpioxt`, `first`, `moon1`), creates the gpiochip, registers pinctrl, and adds the GPIO range for `"sunplus,sp7021-pctl"`.
- Risks: `sunplus,pins` validation checks the pin number but not `pin_func` before indexing `sppctl_list_funcs[pin_func]`, so malformed DT data can cause out-of-range table access. `sppctl_gpio_set_config()` ignores the argument value of `PIN_CONFIG_LEVEL` and always drives low via `direction_output(..., 0)`. The custom config flags only set inversion/open-drain bits; there is no symmetric visible clear path.
- Study notes: the comments are unusually valuable here because the hardware uses masked-write “MOON” registers and dual FIRST/MASTER classification, which is the core mental model for the whole driver.

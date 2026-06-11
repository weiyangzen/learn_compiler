# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed.c

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed.c`
- Generic Aspeed pinctrl/pinmux runtime. It implements the Linux `pinctrl_ops`, `pinmux_ops`, GPIO mux handoff, pinconf get/set helpers, and the common probe path that SoC-specific files call.
- Group/function accessors (`aspeed_pinctrl_get_*`, `aspeed_pinmux_get_*`) are thin views over `struct aspeed_pinctrl_data`. `aspeed_pinctrl_probe()` obtains the parent syscon regmap via `syscon_node_to_regmap()`, stores it in `pdata->scu` and `pdata->pinmux.maps[ASPEED_IP_SCU]`, registers the controller, and stashes driver data.
- `aspeed_pinmux_set_mux()` is the core priority resolver. For each pin in the requested group it walks that pin’s priority lists, disables all higher-priority signal expressions until it finds one whose `.function` matches the requested function, then enables that expression. If the function is absent, it builds debug strings of defined signals/functions and returns `-ENXIO`.
- GPIO muxing is separate in `aspeed_gpio_request_enable()`. The driver identifies GPIO expressions by a naming convention via `aspeed_expr_is_gpio()`: the signal must start with `"GPI"` and exactly match the function name. This intentionally excludes pass-through functions like `GPID0IN/OUT`.
- Pin configuration uses a two-stage lookup: `find_pinconf_config()` finds the register/mask that serves a given `pin_config_param` for a pin range, and `find_pinconf_map()` translates between generic pinconf arguments and register field values. `aspeed_pin_config_group_set()` simply applies the same config to every pin in the group.
- Risks and study notes: mux correctness depends on table ordering and strict naming conventions, not explicit GPIO metadata. `aspeed_sig_expr_disable()` evaluates with `enabled=true` before disabling; that is intentional because it only writes when the expression is currently active. Group config get reads only the first pin of a group, so heterogeneous groups would be problematic if ever introduced.

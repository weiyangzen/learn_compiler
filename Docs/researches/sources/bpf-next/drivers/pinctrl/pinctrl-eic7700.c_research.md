# Research: sources/bpf-next/drivers/pinctrl/pinctrl-eic7700.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-eic7700.c`
- Purpose: ESWIN EIC7700 SoC pinctrl/pinmux/pinconf driver with one-pin groups, per-pin function lists embedded in pin descriptors, and probe-time RGMII I/O-voltage programming from a regulator.
- Important symbols: `struct eic7700_pin`, `struct eic7700_pinctrl`, `eic7700_pins[]`, function enum/name table, `EIC7700_PIN_REG()`, field masks like `EIC7700_FUNC_SEL`/`EIC7700_DS`, `eic7700_pinctrl_init_function_groups()`, and `eic7700_set_mux()`.
- Dependencies/integration: platform MMIO driver using generic pinctrl/pinconf APIs plus a `vrgmii` regulator; it does not implement a gpiochip, but it supports gpiolib-backed pinctrl GPIO request/direction callbacks.
- Behavior notes: every pin is its own group; pinconf exposes bias, input enable, Schmitt, and drive strength in microamps, with a special drive-strength range for RGMII and LPDDR refclk pins. Probe also programs `RGMII*_SEL_MODE` to 1.8V or 3.3V.
- Risks/study notes: unspecified function slots default to `F_DISABLED`, so `gpio_disable_free()` can disable essentially any muxable pin even if “disabled” was not explicitly listed in the macro invocation. Also `pin_config_get()` returns `-EINVAL` when the queried setting is false/inactive, which is a useful semantic detail when interpreting pinconf failures.

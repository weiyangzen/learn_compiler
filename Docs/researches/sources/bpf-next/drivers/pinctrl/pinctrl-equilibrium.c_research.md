# Research: sources/bpf-next/drivers/pinctrl/pinctrl-equilibrium.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-equilibrium.c`
- Purpose: Intel LGM “Equilibrium” pinctrl driver that builds groups/functions dynamically from DT child nodes, manages per-bank pin mux/pad config MMIO, and registers matching gpiochips with optional interrupt-controller support.
- Important symbols: `eqbr_pinctrl_drv_data`, `eqbr_pin_bank`, `eqbr_gpio_ctrl`, `eqbr_irq_*` handlers, `eqbr_set_pin_mux()`, `eqbr_pinconf_{get,set}`, `eqbr_build_groups()`, `eqbr_build_functions()`, `pinbank_probe()`, and `gpiolib_reg()`.
- Dependencies/integration: combines generic pinctrl helpers, generic GPIO chip init, DT-driven group/function descriptions (`pins`, `pinmux`, `groups`, `function` properties), bank discovery via `gpio-ranges`, and MMIO definitions from the local header.
- Behavior notes: pins are auto-named `io-N`; each GPIO bank gets its own generic gpiochip and optional chained IRQ domain; pinconf exposes pull-up/down, open-drain, slew, drive strength, and output-enable by touching pad-control registers or delegating to the paired gpiochip.
- Risks/study notes: `eqbr_irq_type_cfg()` computes `edge_type` but never programs it, so the both-edge path looks incomplete. `pinbank_probe()` scans all DT nodes named `"gpio"` globally rather than only this controller’s children, which can attach unrelated banks. `eqbr_pinconf_set()` handles `PIN_CONFIG_OUTPUT_ENABLE` by forcing output low through `direction_output(..., 0)` and ignores the config argument.

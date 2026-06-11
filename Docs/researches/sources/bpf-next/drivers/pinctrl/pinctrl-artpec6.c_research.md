# Research: sources/bpf-next/drivers/pinctrl/pinctrl-artpec6.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-artpec6.c`
Purpose: Axis ARTPEC-6 pinctrl/pinmux/pinconf driver with static pin tables, group/function tables, and direct MMIO programming for mux, bias, and drive strength.

Important symbols/configuration:
- Hardware constants define mux select, pull/bias (`UDC0/UDC1`), and drive strength fields.
- `artpec6_pin_groups[]` assigns each named peripheral group a fixed pin list and one of four mux configs (`ARTPEC6_CONFIG_0..3`).
- `artpec6_pmx_reg_offset()` handles a non-linear register map with holes.
- Pinmux ops: enumerate static functions/groups, `artpec6_pmx_set()` selects the per-group mux value, `artpec6_pmx_request_gpio()` forces config 0 for lower pins.
- Generic pinconf ops (`.is_generic = true`) support `PIN_CONFIG_BIAS_DISABLE`, `PIN_CONFIG_BIAS_PULL_UP`, `PIN_CONFIG_BIAS_PULL_DOWN`, and `PIN_CONFIG_DRIVE_STRENGTH`.

Dependencies/integration:
- Hooks DT parsing through `pinconf_generic_dt_node_to_map_all`, so mux + config maps are built by the shared generic parser.
- Uses `pinctrl_register()` / `pinctrl_unregister()` rather than devm registration.
- The whole topology is static in this one file: pins, groups, functions, and register mapping.

Risks:
- `uart4grps[]` references `"uart4grp1"`, but only `"uart4grp0"` is visible in `artpec6_pin_groups[]`; that mismatch would break function-group lookup.
- `artpec6_pconf_get()` prints `pmx->pins[pin].name` when `pin >= num_pins`, which would itself index out of bounds on the error path.
- `artpec6_pmx_reset()` iterates `i < ARTPEC6_LAST_PIN` where `ARTPEC6_LAST_PIN` is documented as “97 pins”; with zero-based numbering and 97 visible pins (`0..96`), the last valid pin is skipped.
- `uart3grp1` comment says “Only RX/TX” but uses full `ARRAY_SIZE(uart3_pins0)`.

Study notes:
- This driver is a good example of a classic static pinctrl implementation: no gpiochip, no dynamic tables, and a narrow generic pinconf surface.
- Group `.config` values are the critical link between human-readable function names and the hardware `SEL` field.

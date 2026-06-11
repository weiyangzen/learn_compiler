# Research: sources/bpf-next/drivers/pinctrl/pinctrl-at91-pio4.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-at91-pio4.c`
Purpose: integrated Atmel/Microchip PIO4 pinctrl + gpio + irq controller driver with custom pinconf support and full DT-driven per-pin mux/config parsing.

Important symbols/configuration:
- Hardware register model centers on banked `MSKR/CFGR/PDSR/...` registers; a write to `MSKR` selects which line subsequent `CFGR` accesses target.
- Custom pinconf parameter `ATMEL_PIN_CONFIG_DRIVE_STRENGTH` extends generic pinconf via `atmel_custom_bindings[]` and `pinctrl_desc.custom_params`.
- DT parsing is custom: `atmel_pctl_dt_subnode_to_map()` reads `pinmux` u32 entries using `ATMEL_GET_PIN_NO/FUNC/IOSET` and combines them with generic pinconf parsing from `pinconf_generic_parse_dt_config()`.
- GPIO support includes banked interrupts, multiple get/set helpers, and wake-source bookkeeping.
- Pinconf group/pin ops expose pull-up/down/disable, open-drain vs push-pull, schmitt, debounce, level output, optional slew rate, and the custom drive-strength field.

Dependencies/integration:
- Registers a single pinctrl device and gpiochip covering all banks described by compatible-specific `atmel_pioctrl_data`.
- Uses generic gpio `set_config = gpiochip_generic_config`, so GPIO consumers can flow into pinconf.
- Compatible data controls bank count, last-bank pin count, and whether slew rate is supported.

Risks:
- `atmel_conf_pin_config_set()` interprets `PIN_CONFIG_INPUT_SCHMITT_ENABLE` unusually: `arg == 0` sets the schmitt bit, nonzero clears it.
- `atmel_conf_pin_config_set()` silently ignores unsupported slew-rate requests when the SoC lacks support.
- `atmel_conf_pin_config_set()` writes output level immediately for `PIN_CONFIG_LEVEL`, so configuration ordering matters if clients expect pure metadata changes.
- `atmel_pctl_dt_subnode_to_map()` attaches group config maps for every pin in a node; shared config arrays are reused across generated maps, so lifetime relies on pinctrl map ownership conventions.

Study notes:
- This driver models “one pin equals one group,” unlike older AT91-style grouped-function drivers.
- The `MSKR` + `CFGR` access pattern is the key hardware quirk to remember; every per-pin read/write goes through that selector.

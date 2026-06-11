# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-gpio.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-gpio.c`
Purpose: GPIO-controlled selector for MDIO bus multiplexing, delegating bus creation to the generic mux framework.

Important symbols/config: `mdio_mux_gpio_switch_fn()` writes the desired child value across a GPIO array with `gpiod_multi_set_value_cansleep()`. State only holds the GPIO descriptors and mux handle.

Dependencies/integration: Pure glue over `mdio_mux_init()`, with no controller-local `mii_bus`. Compatible strings include a legacy Cavium name.

Risks/study notes: Selection value is passed straight through as GPIO bit pattern; DT child `reg` values must match wiring exactly.

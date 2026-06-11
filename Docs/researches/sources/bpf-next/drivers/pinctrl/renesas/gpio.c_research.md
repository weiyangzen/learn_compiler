# Research: sources/bpf-next/drivers/pinctrl/renesas/gpio.c

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/gpio.c`
- Purpose: GPIO frontend layered on top of SH PFC metadata and data registers, with optional legacy “function GPIO” support.
- Important symbols: `struct sh_pfc_chip`, `struct sh_pfc_gpio_data_reg`, `gpio_setup_data_regs()`, `gpio_pin_request/free`, direction/get/set helpers, `gpio_function_request()`, `sh_pfc_add_gpiochip()`, and `sh_pfc_register_gpiochip()`.
- Dependencies: Linux `gpio_chip`, pinctrl consumer helpers (`pinctrl_gpio_request`, `pinctrl_gpio_direction_*`), SoC `data_regs`, pin enum metadata, and shared helpers from `core.h`.
- Integration role: maps GPIO offsets to PFC data-register bits using pin enum IDs, caches register shadows for output writes, and exposes either real GPIO ports or deprecated function-selection pseudo-GPIOs depending on config.
- Risks: table correctness is critical. `gpio_setup_data_reg()` `BUG()`s if a pin enum cannot be found in `data_regs`. The code assumes all GPIO data registers live in one memory window chosen from the first data register. Shadow register updates are not visibly locked, so concurrent writers depend on higher-level serialization assumptions.
- Study notes: `gpio_pin_to_irq()` walks SoC-provided `gpio_irq` tables instead of deriving IRQs arithmetically. Function GPIOs are deliberately discouraged: requests emit a one-time deprecation notice and directly call `sh_pfc_config_mux()` with `PINMUX_TYPE_FUNCTION`.

# Research: sources/bpf-next/drivers/pinctrl/pinctrl-apple-gpio.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-apple-gpio.c`
Purpose: Apple SoC unified pinctrl, GPIO, and external IRQ driver built around one register per pin plus grouped interrupt status registers.

Important symbols/configuration:
- Register model: `REG_GPIO(x)` for per-pin config, `REG_IRQ(g, x)` for grouped IRQ status/ack, with bitfields for mode, pull, input enable, drive strength, schmitt, IRQ group, and lock.
- Uses a `regmap` (`regmap_config`) for most register updates, but direct `readl_relaxed()` for live input reads and IRQ status.
- DT mapping is custom: `apple_gpio_dt_node_to_map()` parses a `pinmux` array of packed values using `APPLE_PIN()` / `APPLE_FUNC()` macros from the binding header.
- Pinmux is strict and simple: selector `0` is always GPIO, other selectors map to `"periph1"`..`"periph3"`.
- IRQ flow: startup assigns group 0 and input mode, mask/unmask rewrite the mode field, ack writes a bit to the appropriate `REG_IRQ()` register, chained parent handler fan-outs pending bits to the GPIO irqdomain.

Dependencies/integration:
- Depends on `dt-bindings/pinctrl/apple.h` for packed `pinmux` decoding macros.
- Uses generic pinctrl/pinmux helpers (`pinctrl_generic_add_group()`, `pinmux_generic_add_function()`), so groups are dynamically generated as one group per pin at probe time.
- Registers gpiochip parent IRQ handling only when the DT node also advertises `interrupt-controller`.

Risks:
- `apple_gpio_irq_startup()` hardcodes `REG_GPIOx_GRP` to 0 for every line, while parent-handler dispatch uses per-parent group indices; multi-parent/group semantics deserve scrutiny.
- `apple_gpio_register()` allocates `girq->parents`/`irq_data`, passes them into gpiochip setup, then immediately frees them before returning; if the gpiochip core does not deep-copy those arrays, this is a lifetime bug.
- `apple_gpio_get_reg()` returns `0` on regmap read failure, potentially masquerading as a valid configuration.
- No visible pinconf ops: pull/drive/schmitt fields exist but are only manipulated indirectly through mode/mux paths.

Study notes:
- The driver dynamically sizes itself from DT property `apple,npins`; it is a generic Apple pinctrl block rather than SoC-specific pin tables.
- The design treats each physical pin as both a pinctrl group and a GPIO line, minimizing static metadata.

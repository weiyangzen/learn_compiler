# Research: sources/bpf-next/drivers/net/dsa/qca/qca8k-leds.c

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/qca/qca8k-leds.c`
Purpose: optional LED class/offload support for QCA8K internal PHY port LEDs, including brightness, blink, and `netdev` trigger hardware offload.

- Important symbols: `qca8k_get_enable_led_reg`, `qca8k_get_control_led_reg`, `qca8k_parse_netdev`, `qca8k_led_brightness_set/get`, `qca8k_cled_*`, `qca8k_parse_port_leds`, `qca8k_setup_led_ctrl`.
- Dependencies: LED class APIs, fwnode/device property APIs, regmap, DSA, QCA8K register definitions.
- Integration role: called from `qca8k_setup()` when LED support is compiled in; registers one `led_classdev` per described port LED under DT `ports/.../leds`.
- Hardware model: CPU ports 0 and 6 are unsupported. LED control register layout is irregular, especially for ports 1-3 sharing `QCA8K_LED_CTRL3_REG`, so helper mapping functions are essential.
- Offload model: only `netdev` trigger semantics are supported, converted to hardware rule bits. Non-4Hz blinking falls back to software by returning `-EINVAL`.
- Risks: `qca8k_get_enable_led_reg()` returns `-EINVAL` for unsupported ports, but many callers ignore that return value and proceed using whatever `reg_info` contains. LED naming depends on `priv->internal_mdio_bus->id`, so setup assumes internal MDIO bus registration exists before LED parsing.
- Study notes: good example of feature code tightly coupled to unusual hardware register packing. The trigger mapping is intentionally conservative.

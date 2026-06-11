# Research: sources/bpf-next/drivers/leds/flash/leds-lm3601x.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-lm3601x.c`
- Purpose: regmap/I2C flash driver for TI LM36010/LM36011 family, handling torch/IR mode plus flash strobe and fault reporting.
- Important symbols/configuration: `struct lm3601x_led` stores register map, timeout cache, fault cache, current limits, and `led_mode` distinguishing IR vs torch. Core ops are `lm3601x_brightness_set()`, `lm3601x_strobe_set()`, `_flash_brightness_set`, `timeout_set`, and `fault_get`.
- Dependencies/integration: DT child node selects LED mode via `reg` (`LM3601X_LED_IR` or `LM3601X_LED_TORCH`) and provides max torch/flash current and timeout. The driver registers a single `led_classdev_flash`; no V4L2 sidecar is present here.
- Risks/study notes: `lm3601x_parse_node()` assigns `*fwnode = child` and then unconditionally drops the handle with `fwnode_handle_put(child)` before returning, so the caller may receive a released handle. `strobe_set()` compares a microsecond timeout cache against the raw `LM3601X_CFG_REG` register value before deciding to update, which mixes units and likely makes the comparison ineffective. Fault reads clear hardware flags, so polling order matters.

# Research: sources/bpf-next/drivers/leds/leds-spi-byte.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-spi-byte.c`
Purpose: minimal SPI LED driver for devices whose protocol is a single output byte representing brightness.

Important symbols/configuration: `spi_byte_chipdef` provides `off_value`/`max_value`; `spi_byte_brightness_set_blocking()` writes `brightness + off_value` to SPI. Probe insists on exactly one LED child node and currently supports only `ubnt,acb-spi-led` with range `0x00..0x3f`.

Dependencies/integration: SPI core, LED child fwnode, default-state parsing via `led_init_default_state_get()`, and LED class registration with `devm_led_classdev_register_ext()`.

Risks/study notes: the more complex reverse-engineered protocol modes described in the file header are intentionally not implemented. The startup write used to honor default state ignores its return value.

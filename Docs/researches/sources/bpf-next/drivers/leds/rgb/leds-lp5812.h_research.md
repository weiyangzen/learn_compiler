# Research: sources/bpf-next/drivers/leds/rgb/leds-lp5812.h

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-lp5812.h`
Purpose: private hardware ABI/header for the LP5812 driver.

Important symbols/configuration: defines the full register map, enable/reset/update constants, address encoding helpers, drive/scan-order unions, DT-derived `lp5812_led_config`, and runtime `lp5812_chip` / `lp5812_led` structures.

Dependencies/integration: included only by `leds-lp5812.c`; centralizes the chip’s register and mode vocabulary.

Risks/study notes: several configuration structures use C bitfields and fixed-size arrays keyed by `LED_COLOR_ID_MAX`, so layout assumptions and array bounds live here. This header is the best entry point for understanding the driver’s naming and mode encoding.

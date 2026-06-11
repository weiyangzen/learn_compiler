# Research: sources/bpf-next/drivers/leds/rgb/leds-lp5812.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-lp5812.c`
Purpose: TI LP5812 LED driver supporting single-color and multicolor LEDs, manual PWM brightness control, and multiple scan/drive modes.

Important symbols/configuration: the custom `lp5812_write()`/`read()` split a 10-bit register address across I2C address bits and payload bytes; `parse_drive_mode()` maps strings such as `direct_mode`, `tcm:*`, and `mix:*` into `drive_mode` and `scan_order` bitfields; `lp5812_register_leds()` configures channel current, manual mode, enable bits, and LED class registration from parsed DT descriptions.

Dependencies/integration: OF parsing via `lp5812_of_probe()`, companion header `leds-lp5812.h` for register/struct definitions, and standard LED multicolor registration for grouped channels.

Risks/study notes: `lp5812_update_regs_config()` returns the raw config-error status bit, so a hardware config error becomes a positive nonzero return code that callers treat as failure. Device init/deinit is chip-global, while brightness paths use the mutex only around register access, so multi-register mode/setup sequences are easier to follow than to reuse.

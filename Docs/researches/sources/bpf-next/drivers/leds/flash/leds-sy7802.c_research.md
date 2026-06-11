# Research: sources/bpf-next/drivers/leds/flash/leds-sy7802.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-sy7802.c`
- Purpose: I2C flash/torch LED driver for Silergy `SY7802`, exposing one or two DT-defined outputs through `led_classdev_flash`; key state is in `struct sy7802`/`struct sy7802_led`, with register map defaults in `sy7802_regmap_defs`.
- Important symbols/config: `SY7802_REG_ENABLE` mode bits, per-channel torch/flash current masks, fixed timeout/brightness ranges, `SY7802_LED_JOINT` for dual-source aggregate mode, DT parsing via `led-sources`.
- Integration/risks/study notes: depends on `regmap`, `gpiod`, `regulator`, LED flash core; probe enables regulator, allocates flex-array LEDs, registers child nodes, then validates chip ID. Watch the ordering in `sy7802_probe_dt()`/`sy7802_enable()` because register writes happen before the enable GPIO is asserted, and `sy7802_timeout_set()` writes unlocked while most other register updates take `chip->mutex`.

# Research: sources/bpf-next/drivers/leds/leds-lp5569.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp5569.c`
- Purpose: chip-specific driver glue for TI LP5569, built on the shared `lp55xx` core. It defines LP5569 register map, engine memory layout, self-test flow, sysfs attributes, and the `i2c_driver`.
- Important symbols/config: `LP5569_*` register/bit macros, `LP5569_PAGES_PER_ENGINE=4`, `LP5569_MAX_LEDS=9`, `LP5569_DEFAULT_CONFIG`, `lp5569_cfg` (`struct lp55xx_device_config`), `lp5569_group` sysfs attribute group.
- Core behavior: `lp5569_post_init_device()` enables charge pump/clock/power-save settings, waits for startup busy to clear, then `lp5569_init_program_engine()` preloads a tiny engine program that points each engine at its MUX space and verifies all three engine interrupt bits.
- Diagnostics: `lp5569_led_open_test()` and `lp5569_led_short_test()` manipulate device mode/current/PWM, read `LED_FAULT1/2`, and expose results via `selftest`.
- Dependencies/integration: relies heavily on `leds-lp55xx-common.[ch]` helpers for engine load/run/stop, brightness/current ops, firmware loading, sysfs attribute macros, and generic probe/remove; also depends on DT match `ti,lp5569`.
- Risks/study notes: short-test enable call uses `lp55xx_update_bits(..., LP5569_LED_OPEN_TEST, LP5569_LED_SHORT_TEST)`, which looks suspicious because mask and value target different bits; self-test restores current/brightness by walking `led++`, so the first `lp55xx_led` must represent a contiguous channel array from `i2c_get_clientdata()`.

# Research: sources/bpf-next/drivers/regulator/gpio-regulator.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/gpio-regulator.c`
- Purpose: generic GPIO-controlled regulator driver for rails whose voltage or current level is selected by a GPIO bitfield and optional separate enable GPIO.
- Important symbols: `struct gpio_regulator_data` holds runtime descriptor, GPIO array, state table, and current bitfield state; `gpio_regulator_set_voltage()` and `gpio_regulator_set_current_limit()` pick a matching state and drive the GPIO lines.
- Configuration: OF parser expects `states` pairs (`value`, `gpio-bitmask`), optional `gpios-states`, `regulator-type` (`voltage` or `current`), standard regulator init data, optional `vin-supply`, and optional `enable-at-boot`/`startup-delay-us`.
- Dependencies: platform driver framework, regulator core, OF regulator parsing, GPIO consumer API, public `gpio-regulator.h`.
- Integration role: probe converts DT/platform config into a dynamic `regulator_desc`, acquires level-select GPIOs and optional enable GPIO, computes initial state from GPIO defaults, and registers either a voltage-type or current-type regulator.
- Risks/study notes: voltage selection chooses the smallest acceptable state within `[min,max]`, while current-limit selection chooses the largest acceptable state within range; the undocumented `enable-at-boot` property is explicitly preserved only for DT ABI compatibility; GPIO descriptors are named after the regulator for easier tracing.

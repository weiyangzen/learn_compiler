# Research: sources/bpf-next/drivers/leds/leds-regulator.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-regulator.c`
Purpose: LED driver for rails where “brightness” is represented by regulator enable state and, if supported, by selectable voltage levels.

Important symbols/configuration: `struct regulator_led` wraps a `regulator *vcc`, enable bookkeeping, and a mutex. `led_regulator_get_max_brightness()` derives brightness levels from regulator voltage selectors; `regulator_led_brightness_set()` disables on `LED_OFF`, otherwise optionally sets a voltage and enables the rail.

Dependencies/integration: uses platform data (`struct led_regulator_platform_data`) for legacy label/default brightness, but also attaches to a device fwnode. Binds as OF compatible `regulator-led`.

Risks/study notes: the driver assumes selector count is a sensible proxy for brightness granularity. Voltage-setting failures are logged but do not prevent a subsequent enable attempt unless `regulator_set_voltage()` itself fails.

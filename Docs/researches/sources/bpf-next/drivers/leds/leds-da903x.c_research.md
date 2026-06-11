# Research: sources/bpf-next/drivers/leds/leds-da903x.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-da903x.c`
Purpose: Dialog/Marvell DA9030/DA9034 PMIC LED driver with support for LEDs and vibrator outputs. The core logic is `da903x_led_set()`, which translates generic brightness into chip-specific enable/PWM/current fields depending on platform ID ranges. Dependencies are platform data (`struct led_info`), parent MFD accessors (`da903x_write`), and the LED class. Integration role: lightweight platform subdevice driver keyed by `pdev->id`; risks are platform-data-only configuration, direct scaling formulas with limited validation, and non-devm registration requiring explicit unregister on remove.

# Research: sources/bpf-next/drivers/leds/rgb/leds-group-multicolor.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-group-multicolor.c`
Purpose: builds one multicolor LED out of several existing monochrome LED class devices.

Important symbols/configuration: `leds_gmc_set()` scales group brightness by per-subled `intensity` and each source LED’s own `max_brightness`, then calls `led_set_brightness()` on the underlying monochromatic LEDs. Probe obtains source LEDs through `devm_of_led_get_optional()`, registers one multicolor classdev, and disables write access to each source LED’s sysfs interface while grouped.

Dependencies/integration: platform driver bound to `leds-group-multicolor`, LED multicolor class, and LED core sysfs helpers `led_sysfs_disable()`/`enable()`.

Risks/study notes: grouping order is implicit in the referenced LED list, and the driver does not visibly reject the case of zero referenced LEDs before registration. Only `LED_CORE_SUSPENDRESUME` is propagated from the grouped LEDs.

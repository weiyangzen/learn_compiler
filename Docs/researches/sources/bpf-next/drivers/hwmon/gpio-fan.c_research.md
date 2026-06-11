# Research: sources/bpf-next/drivers/hwmon/gpio-fan.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gpio-fan.c`
Purpose: generic hwmon/platform driver for fans controlled by one or more GPIO outputs, optionally with an alarm GPIO and thermal cooling-device integration.

Important symbols/configuration: `struct gpio_fan_speed` maps logical RPM values to GPIO bit patterns; `gpio-fan,speed-map` DT property provides the RPM/control pairs; `set_fan_speed()` coordinates GPIO writes with runtime PM so the regulator is enabled only for nonzero speed; `pwm1`, `pwm1_enable`, `fan1_target`, and related attrs are implemented manually; `gpio_fan_cool_ops` exposes the same speed states to the thermal subsystem.

Dependencies/integration: uses descriptor-based GPIO APIs, optional regulator `"fan"`, DT parsing, runtime PM, and `devm_thermal_of_cooling_device_register()`. Hwmon exposure uses attribute groups rather than `hwmon_chip_info`, mainly because the driver predates the modern channel API and has conditional visibility rules.

Risks: speed selection is discrete, so `pwm1` is a lossy mapping onto a finite state table. IRQ handler returns `IRQ_NONE` after scheduling alarm work, which is unusual for a handled interrupt. `gpio_fan_stop()` and shutdown paths force speed index 0, so DT authors must ensure index 0 is a safe stop state.

Study notes: this is a good reference for combined hwmon + thermal cooling-device behavior. The DT parsing path is the key integration point: without `gpios`, the driver can still expose only an alarm input.

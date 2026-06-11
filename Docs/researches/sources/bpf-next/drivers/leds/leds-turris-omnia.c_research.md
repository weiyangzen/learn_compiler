# Research: sources/bpf-next/drivers/leds/leds-turris-omnia.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-turris-omnia.c`
Purpose: multicolor board LED driver for Turris Omnia, talking to the MCU over I2C and also exposing global LED brightness and gamma-correction controls.

Important symbols/configuration: each `omnia_led` is a 3-channel multicolor LED with cached RGB channel values, `on` state, and `hwtrig` state. `omnia_led_brightness_set_blocking()` recomputes channel brightnesses with `led_mc_calc_color_components()`, sends color updates only when channels changed, and separately toggles MCU LED on/off state unless hardware trigger mode is active. A private trigger `omnia-mcu` offloads blinking to the MCU.

Dependencies/integration: probe discovers MCU feature bits by finding a sibling I2C client at address `0x2a`, then conditionally enables sysfs `gamma_correction` and optional brightness-change IRQ support. Each DT child must be RGB and `reg < 12`.

Risks/study notes: feature discovery depends on a very specific parent-child bus topology. The controller-level `brightness` sysfs attribute is separate from per-LED brightness and drives MCU global dimming, not individual LED classdev brightness.

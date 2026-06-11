# Research: sources/bpf-next/drivers/leds/leds-net48xx.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-net48xx.c`
- Purpose: minimal platform LED driver for the Soekris net48xx error LED.
- Important symbols/config: fixed GPIO number `NET48XX_ERROR_LED_GPIO=20`, static `net48xx_error_led`.
- Core behavior: brightness callback toggles the NSC/SCx200 GPIO line; module init registers a platform driver and self-created platform device if `scx200_gpio_ops.dev` exists.
- Integration role: standalone platform device/driver pair layered on top of the `scx200_gpio` subsystem.
- Dependencies: `linux/scx200_gpio.h`, `linux/nsc_gpio.h`, platform self-registration.
- Risks/study notes: single fixed LED only; init path depends on another driver populating `scx200_gpio_ops.dev`.

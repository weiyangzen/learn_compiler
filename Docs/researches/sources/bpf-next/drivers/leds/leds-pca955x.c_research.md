# Research: sources/bpf-next/drivers/leds/leds-pca955x.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-pca955x.c`
- Purpose: driver for PCA9550/51/52/53 and IBM PCA9552 LED drivers, with optional GPIO mode.
- Important symbols/config: chip definitions (`bits`, valid slave address mask, blink divisor), selector states `PCA955X_LS_*`, runtime bitmaps `active_blink` and `active_pins`.
- Core behavior: LED selector registers choose ON/OFF/PWM0/PWM1; hardware blink uses shared PWM0 and a single global blink period; variable brightness uses PWM1 and therefore also becomes chip-global.
- Integration role: I2C driver with DT child parsing or platform data; can also register a gpiochip for unclaimed pins.
- Dependencies: SMBus byte ops, LED core, gpiolib, fwnode/OF helpers, DT binding `leds-pca955x.h`.
- Risks/study notes: only one hardware blink period can exist at once; GPIO requests are tracked with a bitmap to avoid overlap with LEDs; address validity is enforced against chip type at probe.

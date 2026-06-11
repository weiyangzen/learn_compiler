# Research: sources/bpf-next/drivers/leds/rgb/leds-ktd202x.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-ktd202x.c`
Purpose: I2C driver for KTD2026/KTD2027, supporting either single-color outputs or grouped multicolor LEDs with shared chip-wide blink timing.

Important symbols/configuration: `ktd202x_led` is a tagged union of plain and multicolor LED classdevs; `ktd202x_brightness_set()` programs channel current registers and updates `CHANNEL_CTRL`; `ktd202x_blink_set()` converts requested on/off delays into the chip’s period/on-time registers and forces channels into PWM1 mode. RGB LEDs are described by child nodes containing per-channel subnodes.

Dependencies/integration: regmap, two regulators (`vin`, `vio`), OF/I2C match data choosing 3 vs 4 hardware channels, and LED/multicolor class registration.

Risks/study notes: the power-management logic is suspicious: `ktd202x_brightness_set()` enables the chip only if `ktd202x_chip_in_use()` is already true, which does not cover the “all LEDs off, now turning first LED on” transition. Blink timing is chip-global through PWM1, so different LEDs cannot independently request arbitrary blink periods.

# Research: sources/bpf-next/drivers/leds/leds-st1202.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-st1202.c`
Purpose: I2C driver for the ST LED1202 12-channel constant-current LED controller with per-channel brightness and pattern sequencing.

Important symbols/configuration: `st1202_setup()` resets/enables the chip and clears channel enables; `st1202_brightness_set()`/`get()` access `ST1202_ILED_REG0 + led_num`; `st1202_led_pattern_set()` writes up to 8 pattern slots of PWM and duration data, then starts pattern execution through `ST1202_CONFIG_REG`. DT child nodes select active LEDs by `reg`.

Dependencies/integration: SMBus byte-data I2C, LED class pattern API, and OF child-node enumeration. Probe activates only channels declared in DT and registers them as `"st1202"` LEDs.

Risks/study notes: `st1202_dt_init()` indexes `chip->leds[reg]` directly without visible bounds or duplicate checks, so malformed DT can corrupt the fixed 12-entry array. The driver splits “channel on/off” (`brightness_set_blocking`) from “intensity register” (`brightness_set`), so understanding LED core callback ordering matters when studying behavior.

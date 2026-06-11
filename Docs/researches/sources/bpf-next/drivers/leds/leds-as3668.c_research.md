# Research: sources/bpf-next/drivers/leds/leds-as3668.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-as3668.c`
- Purpose: Minimal I2C SMBus driver for AMS `AS3668`, exposing up to four independent current-controlled LEDs.
- Important symbols/config: chip ID check at `AS3668_CHIP_ID1_REG`, per-channel current mode register packing, `as3668_channel_mode_set()`, and child `reg` selecting current register/mode mask.
- Integration/risks/study notes: uses plain SMBus ops rather than regmap and registers children through `devm_led_classdev_register_ext()`. There is no locking around the read-modify-write of `AS3668_CURR_MODE_REG`, so concurrent brightness updates across channels can race.

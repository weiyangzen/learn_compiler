# Research: sources/bpf-next/drivers/leds/leds-lm3532.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lm3532.c`
Purpose: TI LM3532 backlight/LED driver using regmap, optional ALS configuration, per-control-bank LED definitions, and optional hardware enable GPIO. Important symbols are `struct lm3532_led`, `lm3532_brightness_set()`, `lm3532_init_registers()`, ALS parsing/config (`lm3532_parse_als()`, `lm3532_als_configure()`), and DT parsing in `lm3532_parse_node()`. Dependencies are I2C/regmap, regulator `vin`, optional `enable` GPIO, child fwnodes with `reg`, `ti,led-mode`, and `led-sources`. Integration role: maps each child to one of three control banks and configures output routing/current/ramping; risks include per-child ALS parsing rewriting shared `priv->als_data`, partial validation of `led-sources`, and continuing after some property errors with only logged diagnostics.

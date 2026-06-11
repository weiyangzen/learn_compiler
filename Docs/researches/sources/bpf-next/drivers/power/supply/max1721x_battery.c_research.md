# Research: sources/bpf-next/drivers/power/supply/max1721x_battery.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max1721x_battery.c`
Purpose: 1-Wire/W1 variant of a Maxim ModelGauge fuel-gauge driver for MAX17211/MAX17215, exposing battery properties through a W1-backed `regmap`. `struct max17211_device_info` stores cached manufacturer/device/serial strings gathered at probe, dynamic `rsense`, and a per-device `power_supply_desc` because the battery name is synthesized from the unique W1 ID. Key symbols are the W1 register map limits, the conversion helpers shared conceptually with the I2C MAX1720x driver, and probe-time string helpers `get_string()`/`get_sn_string()`. Integration is through the W1 family registration (`module_w1_family`), devm W1 regmap setup, and power-supply registration.

Risks/study notes: PRESENT logic uses `!(reg & MAX172XX_BAT_PRESENT)`, so understanding the polarity of `MAX172XX_BAT_PRESENT` is important when validating behavior against hardware docs. Capacity scaling is fixed at `reg * 500` uAh and does not use `rsense`, unlike current scaling; that is a design distinction worth checking against the datasheet if values appear inconsistent.

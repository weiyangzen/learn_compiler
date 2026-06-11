# Research: sources/bpf-next/drivers/gpio/gpio-bd71815.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-bd71815.c`
- Purpose: ROHM BD71815 GPO driver, exposing one or optionally two output-capable lines from the parent PMIC regmap.
- Important symbols/config: single register `BD71815_REG_GPO` carries both output value and drive mode; `set_config()` supports only open-drain vs push-pull; `init_valid_mask()` and probe both honor DT property `rohm,enable-hidden-gpo` to optionally expose a second physically awkward/usually-grounded pin.
- Dependencies/integration/risk/study notes: parent regmap and DT come from the MFD device, while devm lifetime is tied to the platform child; the comments explicitly warn about sysfs/valid-mask mismatch, which explains why probe also reduces `ngpio` unless the hidden pin is enabled.

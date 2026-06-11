# Research: sources/bpf-next/drivers/gpio/gpio-bd71828.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-bd71828.c`
- Purpose: GPIO/GPO driver for BD71828, with three ordinary outputs plus one Hall-input-only line.
- Important symbols/config: per-pin output control registers start at `BD71828_REG_GPIO_CTRL1`; offset 3 (`HALL_GPIO_OFFSET`) is special-cased in `get()`, `set()`, `set_config()`, and `get_direction()` as input-only, reading from `BD71828_REG_IO_STAT`.
- Dependencies/integration/risk/study notes: depends only on parent regmap and platform child instantiation; runtime cannot inspect OTP pin mux choices, so the file assumes non-reserved non-Hall pins are usable outputs, making board description and reserved-range configuration important external context.

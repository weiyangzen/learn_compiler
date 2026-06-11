# Research: sources/bpf-next/drivers/regulator/max77686-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77686-regulator.c`
- Purpose: PMIC regulator driver for MAX77686 with 26 LDOs and 9 bucks, including GPIO-controlled enables for a subset and suspend-mode support.
- Important symbols/config: `max77686_get_opmode_shift()` and `max77686_map_normal_mode()` abstract the awkward per-rail opmode encoding; descriptor macros generate many rails with different ops/ranges; `max77686_of_parse_cb()` optionally grabs `maxim,ena` GPIO for BUCK8/9 and LDO20-22 and rewrites enable mode to `MAX77686_GPIO_CONTROL`.
- Dependencies/integration: platform child under `max77686` MFD; all voltage ops are generic regmap helpers except enable/suspend policies; DVS bucks use `max77686_buck_dvs_ramp_table`.
- Risks/study notes: driver caches desired opmode in software and relies on it for later enable/suspend transitions; if hardware state changes outside the driver, cached state may drift; only specific rails support GPIO-controlled “normal” remapping, which is easy to miss when debugging suspend behavior.

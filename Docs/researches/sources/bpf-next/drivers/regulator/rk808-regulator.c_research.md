# Research: sources/bpf-next/drivers/regulator/rk808-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rk808-regulator.c`
- Purpose: large shared regulator driver for Rockchip RK801/RK805/RK806/RK808/RK809/RK816/RK817/RK818 PMIC families, with per-variant descriptor tables plus custom mode/ramp/suspend logic.
- Important symbols/configuration: descriptor-construction macros (`RK8XX_DESC*`, `RK806_REGULATOR`, `RK817_BOOST_DESC`) compress many regulator definitions; variant tables (`rk801_reg`, `rk805_reg`, `rk806_reg`, `rk808_reg`, `rk809_reg`, `rk816_reg`, `rk817_reg`, `rk818_reg`) are the main ABI/config surface. Custom ops cover DVS GPIO handling on RK808 buck1/2, RK806 split ramp-delay encoding, per-family suspend-enable bitmaps, and mode mapping via `rk8xx_regulator_of_map_mode()`.
- Dependencies/integration: depends heavily on `linux/mfd/rk808.h` for register layout and variant IDs, on regmap-backed regulator core helpers, and on GPIO descriptors for RK808 DVS pins. `rk808_regulator_probe()` selects a descriptor array from `rk808->variant`, optionally parses `"dvs"` GPIOs from DT for RK808 only, then registers every regulator.
- Risks: the file mixes many PMIC generations with subtly different enable semantics, write-mask rules, sleep register offsets, and voltage tables; mistakes in variant selection or descriptor fields would cause silent misprogramming. Several helpers depend on `rdev->desc` layout details such as `apply_bit`, `ramp_mask`, and `vsel_mask`.
- Study notes: key areas are `rk806_set_ramp_delay_dcdc()` for nonstandard MSB handling, `rk808_buck1_2_*` for GPIO-switched DVS banks, and the various `*_set_suspend_*` helpers that encode family-specific sleep behavior.

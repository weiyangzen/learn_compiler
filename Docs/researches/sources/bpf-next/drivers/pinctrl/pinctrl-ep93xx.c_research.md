# Research: sources/bpf-next/drivers/pinctrl/pinctrl-ep93xx.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-ep93xx.c`
- Purpose: group-only pinctrl/pinmux driver for EP93xx variants, with separate static pin tables and mux-group definitions for EP9301/9302, EP9307, and EP9312/9315.
- Important symbols: `struct ep93xx_pmx`, `struct ep93xx_pin_group`, `EP93XX_SYSCON_DEVCFG` bit definitions, per-variant `*_pins[]` and `*_pin_groups[]`, `ep93xx_pmx_functions[]`, and `ep93xx_pmx_set_mux()` which updates the shared syscon register through an auxiliary-device helper.
- Dependencies/integration: auxiliary driver layered on a syscon/regmap provider (`ep93xx_regmap_adev`), pinctrl core, and static function/group tables. Muxing is controlled by global `DeviceCfg` bits rather than per-pin registers.
- Behavior notes: group selection maps to fixed bitmask/value combinations; after writing, the driver rereads `DeviceCfg` and reports mismatches as likely hardware limitations.
- Risks/study notes: `ep93xx_pmx_desc` is a mutable static global rewritten in probe based on model, which is risky if multiple instances/variants exist concurrently. Function-group lists are also global and may name groups not present on every variant. There is a visible table typo as well: EP9307’s `"i2s_on_ac97"` group uses `ac97_ep9301_pins` instead of `ac97_ep9307_pins`.

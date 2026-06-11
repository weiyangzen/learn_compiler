# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8195.c

Source group: `group-003005-909dc067ec18`
Grouped report: `Docs/researches/groups/group-003005-909dc067ec18_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8195.c`

This is the MT8195 SoC pinctrl data file. It follows the same Paris-driver pattern but for a smaller pin count (`0..144`) and seven IO configuration banks (`iocfg0`, `iocfg_bm`, `iocfg_bl`, `iocfg_br`, `iocfg_lm`, `iocfg_rb`, `iocfg_tl`).

Important symbols/configuration:
- `mt8195_pin_*_range[]` define register mappings for mode/dir/di/do, input enable (`IES`), Schmitt trigger (`SMT`), pull-up/down, `PUPD`, `R0`, `R1`, normal drive, advanced drive, and `RSEL`.
- `PINS_FIELD_BASE` is used heavily here to compress contiguous ranges that share register layout, especially in `smt` and `drv` tables.
- `mt8195_pull_type[]` shows a dense mix of pull models:
  - pins `0..5`, `77..96`, `104..107`, `110..127` use `PUPD_R1R0`,
  - several pins such as `8..17`, `29..30`, `34..35`, `44..45` use `PU_PD_RSEL`,
  - many others use simple `PU_PD`.
- `mt8195_pin_rsel_val_range[]` maps RSEL codes to actual pull resistances for four pin groups: `8..17`, `29..30`, `34..35`, `44..45`.
- `mt8195_reg_cals[]` and `mt8195_data` connect the tables to the generic driver and callbacks.

Dependencies and integration role:
- Depends on `pinctrl-mtk-mt8195.h` and `pinctrl-paris.h`.
- Uses the generic Paris probe path and common bias/drive helpers; registration is built-in via `arch_initcall`.
- `mt8195_eint_hw` defines EINT capabilities with `ports = 7`, `ap_num = 225`, `port_mask = 0xf`.
- Device Tree match is `"mediatek,mt8195-pinctrl"`.

Risks and study notes:
- MT8195 mixes three pull-control schemes within a relatively small pin space, so debugging bias issues requires checking `pull_type[]` first, not just the pin number’s `PU/PD` table entry.
- `RSEL` support is narrowly scoped but fully value-mapped; this file is a good reference for how MediaTek pairs raw `RSEL` fields with semantic resistor tables.
- The aggressive use of grouped macros (`PINS_FIELD_BASE`) reduces duplication but raises the risk that a bad shared definition affects multiple adjacent pins at once.

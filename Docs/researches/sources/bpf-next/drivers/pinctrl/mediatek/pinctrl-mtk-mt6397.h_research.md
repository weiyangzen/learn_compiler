# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6397.h

Source group: `group-003007-862eb58f0b76`
Grouped report: `Docs/researches/groups/group-003007-862eb58f0b76_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6397.h`
- Purpose: compact pin definition table for the MT6397 PMIC/companion chip rather than a large application SoC. `mtk_pins_mt6397[]` covers pins `0..40`.
- Important symbols/configuration: `static const struct mtk_desc_pin mtk_pins_mt6397[]`; each `MTK_PIN` entry includes a package ball name like `"N2"` or `"J4"` in addition to logical pin name and mux list. Most pins have `NO_EINT_SUPPORT`, but keypad/row/column and PWM/I2C-related pins expose EINT lines via `MTK_EINT_FUNCTION(2, n)`. Test muxes are common (`TEST_IN*`, `TEST_OUT*`, `TEST_CK*`).
- Dependencies: same legacy/common stack as MT2712: `<linux/pinctrl/pinctrl.h>` plus `"pinctrl-mtk-common.h"`.
- Integration role: gives the MT6397 pinctrl support enough metadata to expose PMIC GPIOs, keypad matrix pins, HDMI sideband pins, SPI/audio lines, and their alternate test routes.
- Risks: package-ball strings matter for board/package documentation and can be silently wrong without build failures. The mix of keypad names, EINT aliases, and alternate 2X/3X peripheral naming suggests board DTS users need exact mux selection, not just pin number matching.
- Study notes: compared with the SoC headers, this table is much smaller and more package-aware. It is a good example of the older descriptor format carrying both logical and physical package naming in the pin record.

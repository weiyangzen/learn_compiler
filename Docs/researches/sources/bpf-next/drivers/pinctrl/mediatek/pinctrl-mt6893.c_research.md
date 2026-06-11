# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6893.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6893.c`
Purpose: MT6893 pinctrl descriptor for the Paris backend, covering mixed pull models, advanced drive strength, and resistor selection.

Important symbols/configuration: 10 base names (`base`, `rm`, `bm`, `bl`, `br`, `lm`, `lb`, `rt`, `lt`, `tl`). Tables define SMT, IES, PU, PD, normal drive, advanced drive (`DRV_ADV`), `PUPD`, `R0`, `R1`, and `RSEL`, in addition to basic mode/dir/DI/DO. `mt6893_pull_type[]` is central: it tags each pin as `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, or `MTK_PULL_PU_PD_RSEL_TYPE`. `mt6893_data` uses combo bias helpers, rev1 drive helpers, raw advanced-drive helpers, and `nfuncs = 8`. `mt6893_eint_hw` exposes `ap_num = 224`.

Dependencies: `pinctrl-mtk-mt6893.h` for pin definitions, `pinctrl-paris.h` for core support and suspend/resume ops.

Integration role: standard MediaTek SoC registration via OF match `mediatek,mt6893-pinctrl` and `mtk_paris_pinctrl_probe`.

Risks: like MT6878, this file mixes several bias-control schemes on one SoC; any mismatch between `pull_type[]` and the per-register tables would produce wrong electrical behavior. `PINCTRL_PIN_REG_SR` is again mapped to `mt6893_pin_dir_range`, which is notable because no dedicated slew-rate table is present.

Study notes: compare with MT6878 to see a similar “modern SoC” shape but different base naming, different EINT debounce source, and more use of raw advanced-drive helpers.

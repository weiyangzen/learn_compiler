# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7986.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7986.c`
- Purpose: MT7986 pinctrl support for two package variants (`mt7986a`, `mt7986b`) sharing one register/mux description but different pin-description tables and OF compatibles.
- Important symbols/configuration: the enum/base-name table models 7 register windows (`gpio`, `iocfg_rt/rb/lt/lb/tr/tl`); `mt7986_pin_*_range[]` describe mode/dir/IO/IES/SMT/PU/PD/DRV/PUPD/R0/R1`; `mt7986_pull_type[]` switches from `PUPD_R1R0` on pins 0-68 to `PU_PD` on 69-100; `MT7986_NOT_BALLOUT_PIN()` marks non-ballout pads in the `mt7986b_pins[]` table; `mt7986a_data` and `mt7986b_data` differ mainly in pin arrays and EINT metadata.
- Dependencies: uses `pinctrl-moore.h`, combo/advanced pull helpers, `mtk_moore_pinctrl_probe()`, and two OF matches: `"mediatek,mt7986a-pinctrl"` and `"mediatek,mt7986b-pinctrl"`.
- Integration role: a shared mux/group catalog feeds both package variants, while the variant-specific pin tables determine which pins are named/present to the core.
- Risks: `mt7986_wf_2g_pins[]` has 10 pins but `mt7986_wf_2g_funcs[]` visibly contains extra entries. More importantly, `mt7986b_pins[]` nulls out pins 41-65, but `mt7986_groups[]` still exposes groups that use those pin numbers (`pcie_pereset`, `uart1`, `uart2`, `emmc_51`, `pcm`, `i2s`), so variant-specific unavailability is not reflected in the shared group table.
- Study notes: the large block comment explaining IOCFG geography is useful context for why `_i_base` exists in the field calculators. Also, `pcm` and `i2s` are defined on the same 62-65 pins with the same mux value, so they are effectively alternate names for the same routing.

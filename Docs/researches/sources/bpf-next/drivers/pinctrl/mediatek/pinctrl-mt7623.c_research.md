# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7623.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7623.c`
- Purpose: MT7623 Moore-style pinctrl driver with a much larger pad set (280 pin entries) and more advanced pin configuration state than MT7622, including IES/SMT, basic pull enable/select, and advanced `PUPD/R0/R1`.
- Important symbols/configuration: `PIN_FIELD15`/`PIN_FIELD16`/`PINS_FIELD16` adapt the generic calculator macros to this SoC’s register packing; `mt7623_pin_*_range[]` cover mode/dir/IO/IES/SMT/pull/drive/TDSEL/advanced pull; `mt7623_data` switches to the `_rev1` bias/drive helpers plus `adv_pull_get/set`; `mt7623_bonding_disable()` clears bond-option registers so mux modes above 8 can be selected.
- Dependencies: depends on `pinctrl-moore.h`, `mtk_moore_pinctrl_probe()`, `mtk_rmw()` for bond-register writes, default register base names, and OF compatible `"mediatek,mt7623-moore-pinctrl"`.
- Integration role: supplies the mux/function inventory used by DT and adds a post-probe hardware step (`mt7623_bonding_disable`) that changes the SoC’s pad availability policy before the driver is considered ready.
- Risks: several visible table inconsistencies stand out. `mt7623_groups[]` contains `"pcie1_1_perst"` twice. `mt7623_pcie_groups[]` omits the defined `pcie1_0_wake` and `pcie1_1_wake` groups. `mt7623_pwm_groups[]` references many nonexistent groups (`pwm_ch5_2` through `pwm_ch7_2`). `mt7623_spi_groups[]` duplicates `"spi2"` and omits `"spi1"`. These are string-level exposure bugs even if the underlying pin arrays are correct.
- Study notes: `mt7623_eint_hw.ap_num = 169` is notably smaller than `ARRAY_SIZE(mt7623_pins)`; the file therefore models more pins than AP-EINT lines. The bond-disable step is the main behavior here beyond pure data declaration.

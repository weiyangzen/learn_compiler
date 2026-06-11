# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7981.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7981.c`
- Purpose: MT7981 Moore-style pinctrl driver with custom register base pages, mixed pull-control models, extensive mux groups, and standard platform-driver glue.
- Important symbols/configuration: `PIN_FIELD_BASE`/`PINS_FIELD_BASE` add an indexed register-base dimension; `mt7981_pin_*_range[]` map mode/dir/IO/IES/SMT/PU/PD/DRV/PUPD/R0/R1`; `mt7981_pull_type[]` splits pins 0-39 into `MTK_PULL_PUPD_R1R0_TYPE` and pins 40-56 into `MTK_PULL_PU_PD_TYPE`; `mt7981_pinctrl_register_base_names[]` names 8 register windows; `mt7981_data` enables combo bias operations and advanced pull helpers.
- Dependencies: relies on `pinctrl-moore.h`, `mtk_moore_pinctrl_probe()`, MediaTek bias/drive helpers including combo/advanced pull paths, and OF compatible `"mediatek,mt7981-pinctrl"`.
- Integration role: this file defines the DT-visible mux surface for watchdog/JTAG/SPI/eMMC/SNFI/UART/PCIe/I2C/Wi-Fi-side debug interfaces and also tells the core which pull-control method applies per pin.
- Risks: several visible naming/data issues. `mt7981_ant_sel_pins[]` lists 14 pins but `mt7981_ant_sel_funcs[]` has only 12 entries. `mt7981_wa_aice_groups[]` references nonexistent `"wm_aice1_1"` and `"wm_aice1_2"` instead of the defined `wm_aice1`/`wm_aice2`. Group names `"wm_aurt_1"` and `"wm_aurt_2"` are typos that become ABI-visible strings. Some comments are stale (`wf0_mode1`/`wf0_mode3` mention impossible GPIO ranges for this 57-pin file).
- Study notes: the mixed `pull_type[]` table is the main architectural distinction here; unlike MT7622/MT7629, bias handling is explicitly per-pin and routed through combo callbacks.

# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7622.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7622.c`
- Purpose: declarative pinctrl description for the MT7622 SoC using the MediaTek Moore-style pinctrl core; it maps register layouts, 103 pins, mux groups, user-visible functions, EINT metadata, and the platform driver hookup.
- Important symbols/configuration: `mt7622_pin_*_range[]` define register bit layouts for mode, dir, input/output, slew rate, SMT, pull up/down, drive edge (`E4`/`E8`), `TDSEL`, and `RDSEL`; `mt7622_reg_cals[]` binds those tables to `PINCTRL_PIN_REG_*`; `mt7622_pins[]` enumerates GPIO/function pin names; `mt7622_groups[]` and `mt7622_functions[]` expose the mux topology to DT; `mt7622_data` selects standard bias/drive callbacks, `gpio_m = 1`, `ies_present = false`, and default register base names.
- Dependencies: relies on `pinctrl-moore.h`, `mtk_moore_pinctrl_probe()`, default MediaTek pinconf helpers, OF match `"mediatek,mt7622-pinctrl"`, and the generic platform driver path.
- Integration role: this file is almost entirely data; board DTS pinctrl states will resolve through the named groups/functions here, and the core will use the register-calculation tables to program the SoC.
- Risks: many subsystems intentionally alias the same pins (`snfi` vs `spi_nor`, multiple UART/I2C/PCIe placements, `rgmii` vs `esw`), so correctness depends on the hard-coded mux numbers and group naming; there is no extra validation in this file. The large number of single-pin ANTSEL groups also means DT consumers must pick exact group names rather than a compact bus-style abstraction.
- Study notes: compared with later MT79xx files, MT7622 is simpler: one default base-name set, no per-pin pull-type table, and no special probe-time fixups beyond the generic Moore probe.

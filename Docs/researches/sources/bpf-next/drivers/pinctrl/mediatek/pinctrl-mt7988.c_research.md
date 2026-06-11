# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7988.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7988.c`
- Purpose: MT7988 Moore-style pinctrl driver for an 84-pin SoC, with many high-speed mux options for XFI/SGMII/PCIe/USB plus standard GPIO, flash, UART, audio, JTAG, and LED routing.
- Important symbols/configuration: `enum mt7988_pinctrl_reg_page` and `mt7988_pinctrl_register_base_names[]` define 6 register windows; `mt7988_pin_*_range[]` cover mode/dir/IO/IES/SMT/PU/PD/DRV/PUPD/R0/R1; `mt7988_pull_type[]` mixes `PUPD_R1R0`, `PU_PD`, and pure `PD` pins; `mt7988_groups[]` is a large catalog of subsystem-specific mux placements; `mt7988_data` enables combo bias and advanced pull operations.
- Dependencies: depends on `pinctrl-moore.h`, MediaTek combo/advanced pinconf helpers, `mtk_moore_pinctrl_probe()`, and OF compatible `"mediatek,mt7988-pinctrl"`.
- Integration role: this file is the central mux inventory for DT on MT7988, especially for shared diagnostic/firmware-debug busses (`tops_*`, `wo*_*`, `xfi_*`, `pcie_*`) that compete for the same pads.
- Risks: there are multiple visible naming mismatches in the ABI-facing group strings. `mt7988_groups[]` defines `"pcie_pmic"` but `mt7988_pmic_groups[]` expects `"pmic"`. A second `"tops_uart0_0"` entry is used where `"tops_uart1_0"` appears intended, and `mt7988_uart_groups[]` then references nonexistent `"tops_uart1_0"`, `"ops_uart0_1"`, and `"ops_uart1_1"`. `mt7988_led_groups[]` references undefined `"wf5g_led0"`/`"wf5g_led1"` groups. These are string-table exposure bugs, not register-layout bugs.
- Study notes: this file has the densest function overloading in the set. The same pin blocks serve PCIe sideband, PHY I2C, UART, debug, flash, and storage roles, so understanding the group-name ABI matters as much as the register tables.

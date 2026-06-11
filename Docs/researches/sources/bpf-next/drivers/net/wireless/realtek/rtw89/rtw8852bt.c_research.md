# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt.c

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt.c`
- Purpose: main chip-description file for RTL8852BT, defining firmware naming, buffer/page/DLE layout, power sequencing, channel helpers, coexistence hooks, and the exported `rtw89_chip_info`.
- Important symbols/configuration: `RTW8852BT_FW_BASENAME`, `rtw8852bt_hfc_*`, `rtw8852bt_dle_mem_pcie`, register arrays for H2C/C2H/WoW, `rtw8852bt_page_regs`, `rtw8852bt_imr_info`, `rtw8852bt_dig_regs`, `rtw8852bt_edcca_regs`, BTC RF parameter tables and monitor registers, `rtw8852bt_chip_ops`, `rtw8852bt_chip_info`.
- Key logic: `rtw8852bt_pwr_on_func` and `rtw8852bt_pwr_off_func` are long ordered register sequences with polling and XTAL-SI writes; `rtw8852bt_bb_reset*`, `rtw8852bt_set_channel*`, and TSSI/ADC helpers prepare RF/BB state during channel changes and calibration windows; `rtw8852bt_btc_set_rfe` and `rtw8852bt_btc_set_wl_txpwr_ctrl` adapt coexistence metadata and power control registers.
- Dependencies: broad cross-subsystem coupling to coexistence (`coex.h`), firmware (`fw.h`), MAC/PHY (`mac.h`, `phy.h`), register definitions, the RFK implementation in `rtw8852bt_rfk.*`, and common 8852B helpers in `rtw8852b_common.h`.
- Integration role: central descriptor consumed by transport modules like `rtw8852bte.c`. It binds generic `rtw89` infrastructure to 8852BT-specific behavior and capabilities.
- Risks: very stateful hardware programming with many magic register values, polling loops, and silent assumptions about efuse validity and path layout. Many chip-info fields are `NULL`, so visible initialization depends heavily on shared/common paths or firmware behavior. Capabilities are explicitly limited here to 2.4/5 GHz and `support_link_num = 0`.
- Study notes: read this file top-down as “static data tables” -> “chip ops callbacks” -> final `rtw89_chip_info`; most real algorithmic complexity is delegated to `rtw8852bt_rfk.c`.

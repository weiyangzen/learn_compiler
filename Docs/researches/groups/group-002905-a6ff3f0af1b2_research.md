## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.h`
- Purpose: declaration-only header for RTL8852B PHY/RF data objects and default config objects defined elsewhere.
- Important symbols: `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, `rtw89_8852b_phy_radiob_table`, `rtw89_8852b_phy_nctl_table`, `rtw89_8852b_trk_cfg`, `rtw89_8852b_dflt_parms`.
- Dependencies: `core.h` for `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms`.
- Integration role: forms the ABI surface for 8852B table/config consumers, likely chip-info builders and init/calibration code.
- Risks: pure declaration coupling; any mismatch with definitions is caught only at link/build time. No local ownership or validation exists here.
- Study notes: this file matters mainly as an inventory of 8852B data assets, not logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852be.c`
- Purpose: PCI transport wrapper for RTL8852BE, wiring generic `rtw89` PCI code to `rtw8852b_chip_info`.
- Important symbols/configuration: `rtw8852b_pci_info` fills PCI DMA/ring/tag/burst policy, register addresses, interrupt handlers, and helper callbacks; `rtw89_8852be_info` selects `.chip = &rtw8852b_chip_info`; PCI IDs are `0xb852` and `0xb85b`.
- Dependencies: Linux PCI/module APIs plus `pci.h`, `reg.h`, `rtw8852b.h`; it relies on shared helpers like `rtw89_pci_probe`, `rtw89_pci_enable_intr`, `rtw89_pci_err_handler`.
- Integration role: bus-specific entrypoint module. It does not implement chip behavior itself; it supplies bus metadata and hands off to common PCI/core code.
- Risks: configuration is mostly hard-coded and static. `ssid_quirks = NULL` means no board-specific exceptions in this visible wrapper. Wrong DMA mask/tag/burst settings would affect runtime stability globally for this device family.
- Study notes: compare this file to `rtw8852bte.c` to isolate what changed for the BT variant; most of the structure is shared boilerplate.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt.c`
- Purpose: main chip-description file for RTL8852BT, defining firmware naming, buffer/page/DLE layout, power sequencing, channel helpers, coexistence hooks, and the exported `rtw89_chip_info`.
- Important symbols/configuration: `RTW8852BT_FW_BASENAME`, `rtw8852bt_hfc_*`, `rtw8852bt_dle_mem_pcie`, register arrays for H2C/C2H/WoW, `rtw8852bt_page_regs`, `rtw8852bt_imr_info`, `rtw8852bt_dig_regs`, `rtw8852bt_edcca_regs`, BTC RF parameter tables and monitor registers, `rtw8852bt_chip_ops`, `rtw8852bt_chip_info`.
- Key logic: `rtw8852bt_pwr_on_func` and `rtw8852bt_pwr_off_func` are long ordered register sequences with polling and XTAL-SI writes; `rtw8852bt_bb_reset*`, `rtw8852bt_set_channel*`, and TSSI/ADC helpers prepare RF/BB state during channel changes and calibration windows; `rtw8852bt_btc_set_rfe` and `rtw8852bt_btc_set_wl_txpwr_ctrl` adapt coexistence metadata and power control registers.
- Dependencies: broad cross-subsystem coupling to coexistence (`coex.h`), firmware (`fw.h`), MAC/PHY (`mac.h`, `phy.h`), register definitions, the RFK implementation in `rtw8852bt_rfk.*`, and common 8852B helpers in `rtw8852b_common.h`.
- Integration role: central descriptor consumed by transport modules like `rtw8852bte.c`. It binds generic `rtw89` infrastructure to 8852BT-specific behavior and capabilities.
- Risks: very stateful hardware programming with many magic register values, polling loops, and silent assumptions about efuse validity and path layout. Many chip-info fields are `NULL`, so visible initialization depends heavily on shared/common paths or firmware behavior. Capabilities are explicitly limited here to 2.4/5 GHz and `support_link_num = 0`.
- Study notes: read this file top-down as “static data tables” -> “chip ops callbacks” -> final `rtw89_chip_info`; most real algorithmic complexity is delegated to `rtw8852bt_rfk.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt.h`
- Purpose: minimal public header for the RTL8852BT chip variant.
- Important symbols: `RF_PATH_NUM_8852BT`, `BB_PATH_NUM_8852BT`, `extern const struct rtw89_chip_info rtw8852bt_chip_info`.
- Dependencies: `core.h`.
- Integration role: gives other compilation units access to the chip descriptor and path-count constants without exposing implementation details.
- Risks: low by itself; correctness depends on staying aligned with the implementation’s actual path assumptions.
- Study notes: this is the variant-identification header used by bus wrappers and RFK code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.c`
- Purpose: RTL8852BT RF calibration/control implementation. The visible file covers RCK, DACK, RXDCK, IQK, DPK, TSSI, RF bandwidth/channel programming, MCC bookkeeping, and chanctx callbacks.
- Important symbols/configuration: version constants like `RTW8852BT_RXDCK_VER`, `RTW8852BT_IQK_VER`, `RTW8852BT_DPK_VER`; enums for RF mode, DPK IDs/steps, IQK types, ADC/DAC clocks; backup register lists; many exported entrypoints such as `rtw8852bt_rck`, `rtw8852bt_dack`, `rtw8852bt_iqk`, `rtw8852bt_rx_dck`, `rtw8852bt_dpk`, `rtw8852bt_tssi`, `rtw8852bt_set_channel_rf`.
- Dependencies: `chan.h`, coexistence, debug, firmware, MAC, PHY, register definitions, `rtw8852bt_rfk_table.h`, and common 8852B helpers. It also consumes deep `rtw89_dev` state (`dpk`, `dack`, `iqk`, `tssi`, `efuse`, `fem`, `rfk_mcc`, `btc`).
- Integration role: this is the algorithmic backend behind chip-op callbacks registered in `rtw8852bt.c`. It coordinates calibration with traffic stop/resume and BT coexistence notifications.
- Notable implementation patterns: heavy save/restore of BB/RF/KIP registers; calibration is path-aware and DBCC-aware via `_kpath`; DPK maintains per-path backup slots and reload checks by channel; TSSI caches alignment data by path/band/channel and reuses parser-driven register tables; channel control updates both “DAV” and “V1” RF register spaces.
- Risks: extremely order-sensitive hardware state machine code with pervasive magic values, polling timeouts, and mutable shared state. Failure handling is mostly “mark fail / bypass / debug log,” so subtle partial-calibration states are plausible. Several helpers use path/phy/channel-context interactions that are easy to regress.
- Study notes: best entrypoints for understanding are `rtw8852bt_iqk`, `rtw8852bt_dpk`, `rtw8852bt_tssi`, and `rtw8852bt_set_channel_rf`; then drill into `_doiqk`, `_dpk_cal_select`, `_tssi_alimentk`, and `_ctrl_ch/_ctrl_bw`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.h`
- Purpose: public prototype header for 8852BT RFK/calibration and RF-channel control routines.
- Important symbols: declarations for exported flows including `rck`, `dack`, `iqk`, `rx_dck`, `dpk_init`, `dpk`, `dpk_track`, `tssi`, `tssi_scan`, `wifi_scan_notify`, `set_channel_rf`, `mcc_get_ch_info`, and `rfk_chanctx_cb`.
- Dependencies: `core.h` for `rtw89_dev`, `rtw89_chan`, `rtw89_phy_idx`, `rtw89_chanctx_idx`, and chanctx state types.
- Integration role: bridges `rtw8852bt.c` and any other callers to the RFK implementation without exposing internal helpers.
- Risks: interface breadth is large; changes here ripple into chip ops and scan/MCC flows quickly.
- Study notes: use this as the exported function map for the much larger `rtw8852bt_rfk.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.c`
- Purpose: declarative register programming tables for 8852BT RFK/TSSI setup, emitted as `rtw89_rfk_tbl` objects via macros.
- Important symbols/configuration: arrays like `rtw8852bt_tssi_sys_defs`, per-path/per-band system tables, init-TXPWR tables, HE-TB tables, DCK tables, DAC-gain tables, slope tables, alignment tables, and final slope-enable tables. `RTW89_DECLARE_RFK_TBL(...)` turns each array into a parser-consumable table object.
- Dependencies: `rtw8852bt_rfk_table.h` and whatever `RTW89_DECL_RFK_WM` / `RTW89_DECLARE_RFK_TBL` expand to.
- Integration role: consumed by `rtw89_rfk_parser()` and `rtw89_rfk_parser_by_cond()` calls in `rtw8852bt_rfk.c`, letting the logic layer select predefined register scripts instead of open-coding every write.
- Risks: the file is dense with literal addresses, masks, and values, so review/debug is data-centric rather than semantic. A single bad constant silently changes hardware behavior. The visible subset is TSSI-focused; no comments explain derivation.
- Study notes: correlate table names directly with callers in `rtw8852bt_rfk.c`; the naming is systematic enough to trace path/band use without reading every row.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.h`
- Purpose: extern declarations for the RFK/TSSI table objects defined in `rtw8852bt_rfk_table.c`.
- Important symbols: one `extern const struct rtw89_rfk_tbl ..._tbl` per system/init/slope/alignment table.
- Dependencies: `phy.h` for `struct rtw89_rfk_tbl`.
- Integration role: narrow ABI between the parser-driven RFK data file and the RFK logic file.
- Risks: declaration/definition skew would be a link-time failure; otherwise this file is low-risk.
- Study notes: useful as an index of available parser tables and their naming scheme.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bte.c`
- Purpose: PCI transport wrapper for the RTL8852BT/“8852BE-VT” variant, reusing generic PCI operations but selecting `rtw8852bt_chip_info`.
- Important symbols/configuration: `rtw8852bt_pci_ssid_quirks` adds one HP subsystem quirk (`103C:88E9`) enabling `RTW89_QUIRK_THERMAL_PROT_110C`; `rtw8852bt_pci_info` is almost identical in shape to the 8852BE PCI info; `rtw89_8852bte_info` points at `rtw8852bt_chip_info`; PCI ID table contains `0xb520`.
- Dependencies: Linux PCI/module APIs plus `pci.h`, `reg.h`, `rtw8852bt.h`, and shared `rtw89_pci_*` helpers.
- Integration role: module-level binding layer for the BT silicon variant over PCIe.
- Risks: quirk handling is narrowly scoped to one subsystem entry; all other devices get the generic configuration path. Like `rtw8852be.c`, this file trusts static transport settings entirely.
- Study notes: diff against `rtw8852be.c` to isolate variant-specific transport differences; the main semantic delta here is chip selection plus the SSID quirk table.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bu.c`
- Purpose: USB transport wrapper for RTL8852BU, mapping generic USB core logic onto `rtw8852b_chip_info`.
- Important symbols/configuration: `rtw8852b_usb_info` provides USB register offsets, `rx_agg_alignment = 8`, and DMA-to-bulkout endpoint mapping; `rtw89_8852bu_info` selects `.chip = &rtw8852b_chip_info`; the USB ID table contains many vendor/product pairs for rebadged devices.
- Dependencies: Linux USB/module APIs plus `rtw8852b.h`, `reg.h`, `usb.h`; runtime is delegated to `rtw89_usb_probe` and `rtw89_usb_disconnect`.
- Integration role: bus-specific module front-end for USB-attached 8852B hardware.
- Risks: endpoint/DMA mapping is fixed in the static table, so device-specific divergence would be hard to absorb here. No visible per-device quirk table exists despite the broad ID list.
- Study notes: compared with the PCI wrappers, this file is thinner; almost all behavior is in common USB code and shared 8852B chip logic.

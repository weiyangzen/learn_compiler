## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.h`
- Purpose: declaration-only header exposing 8851B chip-specific table/config objects to the wider `rtw89` driver.
- Important symbols: `rtw89_8851b_phy_bb_table`, `rtw89_8851b_phy_bb_gain_table`, `rtw89_8851b_phy_radioa_table`, `rtw89_8851b_phy_nctl_table`, `rtw89_8851b_trk_cfg`, `rtw89_8851b_dflt_parms`, `rtw89_8851b_rfe_parms_conf[]`.
- Dependencies: includes `core.h` for `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_rfe_parms`, and `struct rtw89_rfe_parms_conf`.
- Integration role: acts as the ABI boundary between chip-agnostic logic and generated/static per-chip register tables; consumers can bind these symbols into `rtw89_chip_info`.
- Risks: no validation or sizing information is present here, so mismatches between declarations and definitions elsewhere would only surface at compile/link time.
- Study notes: useful as an index of which hardware description assets exist for 8851B; actual behavior lives entirely in the corresponding `.c`/table definition units.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851be.c`
- Purpose: PCI transport glue for the RTL8851BE variant; it binds generic `rtw89` PCI code to 8851B chip info and a Realtek PCI device ID.
- Important configuration: `rtw8851b_pci_info` defines AX-generation PCI DMA/ring/tag/burst settings, interrupt helpers, register addresses/bitmasks, channel mask selection, and callback hooks such as `rtw89_pci_probe`, `rtw89_pci_enable_intr`, `rtw89_pci_parse_rpp`.
- Important symbols: `rtw89_8851be_info`, `rtw89_8851be_id_table`, `rtw89_8851be_driver`.
- Dependencies: Linux PCI/module APIs plus internal `pci.h`, `reg.h`, and `rtw8851b.h`; relies on external `rtw8851b_chip_info`, `rtw89_pm_ops`, and `rtw89_pci_err_handler`.
- Integration role: publishes the module-facing `pci_driver`, associates vendor/device `0xb851` with `rtw89_8851be_info`, and passes chip/bus metadata via `driver_data`.
- Risks: correctness is highly table-driven; wrong ring mode, register offsets, DMA busy masks, or TX channel masks would break bring-up in ways that are hard to diagnose from this file alone.
- Study notes: this file contains no chip algorithms, only bus binding. For behavior, follow `rtw8851b_chip_info` and generic PCI helpers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851bu.c`
- Purpose: USB transport glue for RTL8851BU devices, analogous to the PCI file but for the USB HCI path.
- Important configuration: `rtw8851b_usb_info` maps USB register addresses and bulk-out endpoint IDs for each DMA queue; `rx_agg_alignment = 8` is the visible RX aggregation constraint.
- Important symbols: `rtw89_8851bu_info`, `rtw_8851bu_id_table`, `rtw_8851bu_driver`.
- Dependencies: Linux USB/module APIs plus `rtw8851b.h`, `reg.h`, and `usb.h`; depends on generic `rtw89_usb_probe` / `rtw89_usb_disconnect`.
- Integration role: exposes supported USB IDs, including Realtek and rebadged vendor IDs, and connects them to shared 8851B chip logic through `driver_info`.
- Risks: endpoint-to-DMA mapping is critical and entirely declarative here; a bad mapping would misroute traffic without any local safeguards.
- Study notes: notable because copyright starts in 2025 and the ID table includes multiple OEM dongles; functionality still delegates almost everything to common USB/chip layers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a.c`
- Purpose: primary RTL8852A chip description and operation implementation. It defines hardware resource tables, EFUSE/PHYCAP parsing, channel/bandwidth control, power trim, TX power handling, coexistence hooks, PMAC test helpers, and the exported `rtw8852a_chip_info`.
- Important configuration/data:
  - Firmware identity: `RTW8852A_FW_BASENAME`, `RTW8852A_FW_FORMAT_MAX`, `MODULE_FIRMWARE(...)`.
  - HCI resource setup: separate HFC/DLE layouts for PCIe and USB via `rtw8852a_hfc_*` and `rtw8852a_dle_mem_*`.
  - Power sequencing: `rtw8852a_pwron[]`, `rtw8852a_pwroff[]`, then `pwr_on_seq_8852a[]` / `pwr_off_seq_8852a[]`.
  - Register maps and thresholds: H2C/C2H registers, page regs, NHM thresholds/report layouts, IMR/XTAL/RFKill/DIG/EDCCA tables, SCO thresholds, BTC monitor registers, RSSI thresholds.
- Important behaviors:
  - EFUSE/PHYCAP parsing: `rtw8852a_read_efuse`, `rtw8852a_read_phycap`, `rtw8852a_efuse_parsing_tssi`, thermal/PA-bias trim helpers.
  - Channel control: `rtw8852a_set_channel_mac`, `rtw8852a_set_channel_bb`, `rtw8852a_ctrl_ch`, `rtw8852a_ctrl_bw`, spur elimination, BB reset sequencing.
  - Calibration integration: `rtw8852a_rfk_init`, `rtw8852a_rfk_channel`, `rtw8852a_rfk_scan`, `rtw8852a_rfk_track` are thin orchestration points into RFK code.
  - TX power: `rtw8852a_set_txpwr*`, UL TB offset handling, reference codeword generation, init of MAC TX power unit.
  - Coexistence: `rtw8852a_btc_*` functions populate module info, set WL priorities, TX power control, RX gain, BT counters, and RF TRX policies.
- Dependencies: broad internal dependency surface on `coex.h`, `fw.h`, `mac.h`, `phy.h`, `reg.h`, `txrx.h`, `rtw8852a_rfk.h`, `rtw8852a_table.h`; many callbacks are generic `rtw89_*` helpers.
- Integration role: `rtw8852a_chip_ops` and `rtw8852a_chip_info` are the central vtable/descriptor consumed by bus-specific frontends. This is the file that turns generic `rtw89` infrastructure into an RTL8852A implementation.
- Risks:
  - Large amounts of hard-coded register programming and magic constants; subtle mistakes would be hardware-visible and difficult to unit test.
  - Several flows depend on `dbcc_en`, band, HCI type, chip cut (`hal.cv`), or external PA/LNA presence; path-specific branching is dense.
  - Some helpers silently fall through or only log warnings on invalid states, so failure modes may degrade behavior instead of hard failing.
- Study notes: treat this as the top-level chip binding file. The most important anchor points are `rtw8852a_chip_ops`, `rtw8852a_chip_info`, EFUSE parsing, channel/bandwidth setters, and the RFK entrypoints that delegate into `rtw8852a_rfk.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a.h`
- Purpose: public chip header for RTL8852A-specific data layouts and exported helpers.
- Important symbols:
  - `RF_PATH_NUM_8852A` fixes the chip at two RF paths.
  - `enum rtw8852a_pmac_mode` defines PMAC test modes: `NONE_TEST`, `PKTS_TX`, `PKTS_RX`, `CONT_TX`.
  - EFUSE layout structs: `rtw8852au_efuse`, `rtw8852ae_efuse`, `rtw8852a_tssi_offset`, `rtw8852a_efuse`.
  - PMAC control struct: `rtw8852a_bb_pmac_info`.
  - Exports: `rtw8852a_chip_info` plus PMAC/BB helper prototypes.
- Dependencies: includes `core.h` for core driver types/constants like `ETH_ALEN`, TSSI group sizes, `struct rtw89_dev`, `struct rtw89_chan`, and `enum rtw89_phy_idx`.
- Integration role: defines the binary layout expected by EFUSE parsing code in `rtw8852a.c` and exposes chip-specific test/control helpers used by RFK/TSSI code.
- Risks:
  - `struct rtw8852a_efuse` is packed and bitfield-heavy; layout changes would directly affect hardware data parsing.
  - The anonymous union for USB/PCIe MAC address locations means callers must choose the correct HCI-specific member, which `rtw8852a_read_efuse()` does explicitly.
- Study notes: this header is essential for understanding how raw EFUSE bytes map into thermal/TSSI/power metadata and how PMAC test traffic is configured.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.c`
- Purpose: RTL8852A radio-frequency calibration engine. It implements RCK, DACK, IQK, RX DCK, DPK, TSSI setup/tracking, and scan-time TSSI handling, with extensive direct RF/BB register programming.
- Major subsystems:
  - Calibration path selection and state backup: `_kpath`, `_rfk_backup_*`, `_rfk_restore_*`, `_wait_rx_mode`.
  - DACK/ADDCK: `_addck*`, `_dack*`, `_dac_cal`, and diagnostic dump/reload logic preserve calibration outputs in `rtwdev->dack`.
  - IQK: `_iqk_*` family handles per-path/channel TX/RX IQ calibration, LOK, CFIR/FFT debug reads, DBCC vs non-DBCC paths, and result bookkeeping in `rtwdev->iqk`.
  - RX DCK: `_set_rx_dck`, `_rx_dck` perform AFE/RFC-based RX DC calibration with optional TSSI pause/resume.
  - DPK: `_dpk_*` family covers table selection, AGC search, sync/gain-loss checks, PA linearization state fill, reload/bypass decisions, and thermal tracking state in `rtwdev->dpk`.
  - TSSI: `_tssi_*` family programs thermal meter tables, DE offsets from EFUSE/trim, slope/gap/PAK tables, high-power tracking behavior, pre-TX measurement, scan-time averaging, and runtime tracking.
- Important integration symbols: exported wrappers `rtw8852a_rck`, `rtw8852a_dack`, `rtw8852a_iqk`, `rtw8852a_rx_dck`, `rtw8852a_dpk`, `rtw8852a_dpk_track`, `rtw8852a_tssi`, `rtw8852a_tssi_scan`, `rtw8852a_tssi_track`, `rtw8852a_wifi_scan_notify`.
- Dependencies: very heavy on `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852a.h`, `rtw8852a_rfk.h`, `rtw8852a_rfk_table.h`, `rtw8852a_table.h`; many flows notify BTC via `rtw89_btc_ntfy_wl_rfk`.
- Integration role: this is the calibration backend called from `rtw8852a.c` chip ops. It mutates persistent per-device calibration state and coordinates with scheduler stop/resume, BB resets, and TSSI/BT coexistence.
- Risks:
  - The file is extremely stateful: operations depend on saved RF/BB values, current channel context, TSSI mode, DBCC state, external FEM flags, and prior calibration outputs.
  - Polling/time-based waits (`read_poll_timeout_atomic`, `fsleep`, `mdelay`, `udelay`) imply tight hardware sequencing requirements and possible timeout paths.
  - Many routines assume exact register table semantics from `*_rfk_table.h`; table or register drift would invalidate the procedural logic.
  - Debug helpers expose many internal checkpoints, which is good for bring-up but also signals that failures are expected to be subtle and hardware-specific.
- Study notes:
  - Start from the exported wrapper functions at the bottom, then map inward to `_dpk`, `_iqk`, `_rx_dck`, and `_tssi`.
  - For TSSI, the most useful reading path is EFUSE/trim group selection, `_tssi_set_efuse_to_de`, then `_tssi_track`.
  - For DPK/IQK, focus on backup/restore boundaries and the one-shot trigger functions; those are the orchestration choke points.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.h`
- Purpose: prototype header for the RTL8852A RF calibration/TSSI entrypoints.
- Important symbols: declarations for `rtw8852a_rck`, `rtw8852a_dack`, `rtw8852a_iqk`, `rtw8852a_rx_dck`, `rtw8852a_dpk`, `rtw8852a_dpk_track`, `rtw8852a_tssi`, `rtw8852a_tssi_scan`, `rtw8852a_tssi_track`, `rtw8852a_wifi_scan_notify`.
- Dependencies: includes `core.h` for driver/device/channel-context types.
- Integration role: forms the callable surface used by `rtw8852a.c` chip ops and other chip-level orchestration code; it cleanly separates high-level chip binding from RFK implementation internals.
- Risks: minimal by itself, but its prototype set reveals that calibration is split across channel-context-aware entrypoints, so caller sequencing matters.
- Study notes: useful as a compact map of the supported calibration lifecycle: initial RCK/DACK, per-channel IQK/RXDCK/DPK, runtime DPK/TSSI tracking, and scan notifications.

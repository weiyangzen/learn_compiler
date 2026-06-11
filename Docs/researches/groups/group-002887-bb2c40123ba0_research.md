## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.h`
- Purpose: thin declaration header for RTL8822B hardware configuration tables. It exposes the table symbols but contains no data or logic.
- Important symbols: `rtw8822b_mac_tbl`, `agc_tbl`, `bb_tbl`, per-board-page tables (`bb_pg_type2/3/5_tbl`), per-path RF tables (`rf_a_tbl`, `rf_b_tbl`), and per-type transmit-power-limit tables (`txpwr_lmt_type0/2/5_tbl`).
- Dependencies: relies on `struct rtw_table` being defined elsewhere in the rtw88 core.
- Integration role: lets chip-specific code and bus frontends refer to shared 8822B init/calibration tables without embedding them here.
- Risks and study notes: the contract is purely symbol naming/type matching. Any mismatch between these `extern` declarations and the actual table definitions will fail at link time. The table naming also hints that RFE/board variants are selected by “type” rather than separate code paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822be.c`
- Purpose: PCI transport binding for RTL8822BE.
- Important symbols/configuration: `rtw_8822be_id_table` matches Realtek PCI device `0xB822`; `.driver_data` stores `&rtw8822b_hw_spec`. `rtw_8822be_driver` wires generic PCI callbacks: `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, `rtw_pm_ops`, and `rtw_pci_err_handler`.
- Dependencies: Linux PCI/module APIs, local `pci.h`, and the shared 8822B chip description in `rtw8822b.h`.
- Integration role: this file does not implement device logic; it hands transport discovery and lifecycle to the common rtw88 PCI layer while selecting the 8822B hardware spec.
- Risks and study notes: behavior depends almost entirely on generic PCI code and `rtw8822b_hw_spec`. There are no local quirks or per-subdevice exceptions, so any PCIe-specific oddities must be handled outside this wrapper.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822bs.c`
- Purpose: SDIO transport binding for RTL8822BS.
- Important symbols/configuration: `rtw_8822bs_id_table` matches `SDIO_DEVICE_ID_REALTEK_RTW8822BS`; `.driver_data` again points at `&rtw8822b_hw_spec`. `rtw_8822bs_driver` uses `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, and `rtw_sdio_pm_ops`.
- Dependencies: Linux SDIO/MMC APIs, `main.h`, `sdio.h`, and `rtw8822b.h`.
- Integration role: the SDIO analogue of the PCI wrapper. It bridges enumeration/power-management events into the generic SDIO core while selecting the common 8822B chipset description.
- Risks and study notes: local logic is minimal, so correctness hinges on SDIO core helpers and the `driver_data` chip-spec handoff. The SDIO PM hooks are attached via the nested `.drv.pm` field, which is easy to miss when tracing suspend/resume behavior.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822bu.c`
- Purpose: USB transport binding for RTL8822BU and many rebadged OEM USB adapters.
- Important symbols/configuration: `rtw_8822bu_id_table` is a large VID:PID whitelist; every entry routes to `&rtw8822b_hw_spec` through `.driver_info`. `rtw8822bu_probe()` is just a pass-through to `rtw_usb_probe()`. `rtw_8822bu_driver` only supplies `.probe` and `.disconnect`.
- Dependencies: Linux USB/module APIs, `main.h`, `usb.h`, and `rtw8822b.h`.
- Integration role: broad device-ID coverage layer for the generic rtw88 USB implementation. This file is where board branding differences are normalized back to one 8822B core.
- Risks and study notes: maintenance risk is concentrated in the ID table. Missing IDs prevent binding; wrong IDs can bind unsupported hardware. There are no per-device quirks despite diverse OEM products, so compatibility assumptions live in the shared USB path.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c.c`
- Purpose: the main RTL8822C chip implementation. It provides the chip ops, init/calibration flows, coexistence tables, power sequences, firmware-dump support, PHY/MAC programming, and the exported `rtw8822c_hw_spec`.
- Important symbols/configuration:
  - `rtw8822c_hw_spec`: central descriptor consumed by the rtw88 core. It binds ops, firmware names, buffer sizes, efuse sizes, page/RQPN tables, RF/baseband tables, coexistence parameters, power-tracking tables, and WoWLAN support.
  - `rtw8822c_ops`: chip callback vtable for power, efuse parsing, MAC/PHY init, channel setting, RF read/write, TX power programming, calibration/tracking, beamforming, coexistence, LED control, and txdesc checksum.
  - Calibration subsystems are substantial: DACK/DAC calibration (`rtw8822c_rf_dac_cal` and helpers), TX gain/offset calibration (`rtw8822c_txgapk*`), IQK (`rtw8822c_do_iqk`), DPK (`rtw8822c_do_dpk` and large helper state machine), LCK, CFO tracking, power tracking, adaptivity, and CCK packet-detect tuning.
  - MAC/PHY programming is mostly direct register scripting with many chip-local constants (`WLAN_*`, `REG_*`, `BIT_*`) plus table loads via `rtw_phy_load_tables()` and `rtw_load_table()`.
  - Transport-agnostic efuse parsing is split by HCI type: `rtw8822ce/cu/cs_efuse_parsing()` extract the MAC address from different layout variants after common efuse fields are decoded.
- Dependencies:
  - Heavy reliance on the common rtw88 infrastructure via headers such as `main.h`, `phy.h`, `fw.h`, `coex.h`, `bf.h`, `efuse.h`, `mac.h`, `reg.h`, `util.h`, `debug.h`.
  - Uses generic helpers like `rtw_write32_mask`, `rtw_read_rf`, `rtw_load_table`, `check_hw_ready`, `read_poll_timeout`, `ewma_thermal_*`, `rtw_bf_*`, `rtw_fw_*`, `rtw_coex_*`, and rate/power helpers from the core.
  - Consumes chip-local tables declared elsewhere (`rtw8822c_mac_tbl`, `agc_tbl`, `bb_tbl`, RF tables, DPK tables, etc.).
- Integration role:
  - This is the chip-specific backend that all RTL8822C frontends would plug into by passing `&rtw8822c_hw_spec`.
  - It translates generic driver operations into RTL8822C register/RF transactions and manages state persisted in `rtw_dev`, especially `efuse`, `hal`, `dm_info`, coexistence, and calibration caches.
  - It also embeds board-policy data: RFE definitions, coexistence table sets, TDMA patterns, AFH info, interface PHY parameter tables, and power-on/off command sequences.
- Risks:
  - The file is highly timing- and state-sensitive: long register scripts, polling loops, restore paths, and RF mode transitions mean small changes can break bring-up or calibration.
  - Many paths depend on saved hardware state (`backup` arrays, `dm_info` caches, DPK/DACK restore flows). Incomplete restore logic would create hard-to-reproduce RF regressions.
  - Visible indexing deserves review: `backup_rf[path * i + i]` in DAC backup/restore collapses to index `0` when `DACK_RF_8822C == 1`, so path-B data appears to overwrite path-A unless another invariant makes this safe.
  - Several loops use `<= rtwdev->hal.rf_path_num` while only A/B values are explicitly populated in surrounding code; that assumption should be checked against the destination array sizing and the meaning of `rf_path_num`.
  - Most hardware programming is opaque “magic value” sequencing. Validation depends more on matching vendor flow than on local readability.
- Study notes:
  - Read the file as layered subsystems rather than linearly: efuse parsing; MAC init; PHY/channel/path config; receive PHY-status parsing; TX power programming; RFK/calibration blocks; coexistence; then static capability tables and `rtw8822c_hw_spec`.
  - `rtw8822c_phy_set_param()` is a useful top-level entry for PHY bring-up, while `rtw8822c_phy_calibration()` is the top-level RF calibration entry.
  - `rtw8822c_do_dpk()` and `rtw8822c_txgapk()` are effectively embedded calibration state machines and are easier to follow by tracing their top-level orchestration first.
  - The bottom third of the file is mostly declarative data describing chip capabilities and board-policy tables rather than active logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c.h`
- Purpose: RTL8822C chip-local definitions shared with the implementation: efuse layout structs, DPK enums, table helper macro, PHY-status extractors, register addresses, bitfields, and efuse offsets.
- Important symbols/configuration:
  - Efuse layout types: `struct rtw8822c_efuse` plus transport-specific unions `rtw8822ce_efuse`, `rtw8822cu_efuse`, `rtw8822cs_efuse`.
  - Calibration/control enums: `enum rtw8822c_dpk_agc_phase`, `enum rtw8822c_dpk_one_shot_action`.
  - Table helper: `RTW_DECL_TABLE_DPK(name)` builds a `struct rtw_table` with `rtw8822c_parse_tbl_dpk`.
  - Hardware parsing macros: `GET_PHY_STAT_P0_*` and `GET_PHY_STAT_P1_*` decode little-endian PHY status pages.
  - Large register/bit namespace for BB/RF/MAC programming, especially DPK/DACK/TXGAPK-related registers.
- Dependencies: `asm/byteorder.h` for endian-safe extractors; forward knowledge of core types like `struct rtw_dev`, `struct rtw_table`, and `struct rtw_chip_info`.
- Integration role: this is the contract layer that lets `rtw8822c.c` speak in symbolic register names and lets other chip tables/code share exact efuse and PHY-status layouts.
- Risks and study notes:
  - The packed efuse structs and bitfields are layout-sensitive; changes here affect on-flash parsing correctness.
  - PHY-status macros cast byte buffers to `__le32 *` and use fixed offsets, so they assume the buffer shape exactly matches firmware/hardware format.
  - The header is dense but organized: efuse structures first, then DPK helpers, then PHY-status extractors, then register/bit definitions, then efuse offset constants.

# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/core.c

Source group: `group-002857-36a049d9f980`
Grouped report: `Docs/researches/groups/group-002857-36a049d9f980_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/core.c`
Purpose: this is the main `rtl8xxxu` USB Wi-Fi driver body. It binds supported Realtek USB IDs to chip-specific `rtl8xxxu_fileops`, performs firmware/PHY/RF bring-up, exposes `ieee80211_ops` to mac80211, manages USB RX/TX URBs, parses descriptors/PHY stats, handles AP/STA state, and implements calibration, rate adaptation, key programming, and some Bluetooth coexistence logic.

Important symbols and configuration:
- Module-level knobs: `rtl8xxxu_debug`, `rtl8xxxu_dma_aggregation`, `rtl8xxxu_dma_agg_timeout`, `rtl8xxxu_dma_agg_pages`, plus many `MODULE_FIRMWARE(...)` declarations.
- Static radio/channel data: `rtl8xxxu_rates`, `rtl8xxxu_channels_2g`, `rtl8xxxu_supported_band`.
- Large register programming tables: `rtl8723a_phy_1t_init_table`, `rtl8192cu_phy_2t_init_table`, `rtl8188ru_phy_1t_highpa_table`, `rtl8xxx_agc_standard_table`, `rtl8xxx_agc_highpa_table`. These are essentially device-init ROM tables encoded in C.
- Register access helpers: `rtl8xxxu_read8/16/32`, `rtl8xxxu_write8/16/32`, mask/set/clear helpers, RF register helpers, and bulk `rtl8xxxu_writeN`.
- Firmware path: `rtl8xxxu_load_firmware()` validates the firmware signature and copies the image; `rtl8xxxu_download_firmware()` pages it into device RAM; `rtl8xxxu_start_firmware()` waits for checksum/init-ready bits.
- Main hardware init path: `rtl8xxxu_init_device()` orchestrates power-on, queue/page layout, firmware, MAC/BB/RF init, LLT, quirks, interrupts, RX filter, EDCA, calibration, thermal meter, rate reporting, CFO tracking setup.
- mac80211 entry points are centralized in `rtl8xxxu_ops`, including `.tx`, `.start`, `.stop`, `.config`, `.bss_info_changed`, `.set_key`, `.ampdu_action`, `.sta_add`, `.sta_remove`, and AP support hooks.
- USB device binding is in `dev_table[]` and `rtl8xxxu_probe()/rtl8xxxu_disconnect()`.

Dependencies and integration role:
- Uses Linux USB control/bulk/int URB APIs, `request_firmware()`, mac80211/cfg80211 types and callbacks, debugfs, LED classdev, delayed work/workqueues, and kernel bitfield/endian helpers.
- Heavy indirection through `priv->fops` is the main chip-family integration seam. This file assumes chip-specific implementations exist for power, efuse parsing, PHY/RF init, TX descriptor flavor, LED control, calibration variants, etc.
- Includes `regs.h` and `rtl8xxxu.h`; almost all register constants, descriptor layouts, `struct rtl8xxxu_priv`, and `rtl*_fops` definitions are external to this file.

Key implementation areas:
- USB register/RF I/O: serialized by `usb_buf_mutex`; special-case address remapping for `RTL8710B`.
- PHY/RF calibration: IQK, LC calibration, CFO/crystal-cap tracking, ADDA/MAC/BB save-restore flows, similarity comparison for multiple calibration runs.
- Channel/power config: separate gen1/gen2 channel programming and TX power handling, with RF path count and HT20/40 logic.
- RX/TX datapath: builds chip-specific TX descriptors, computes TX checksum, submits anchored URBs, parses 16-byte and 24-byte RX descriptor formats, extracts PHY stats and RSSI, and routes C2H reports.
- Security/keying: CAM programming via `rtl8xxxu_cam_write()`, maps Linux ciphers to device security modes, tracks CAM allocation.
- Multi-interface/AP support: two-port bookkeeping in `priv->vifs[]`, beacon update work, MAC/BSSID register switching, limited iface combinations.
- Bluetooth coexistence: only explicitly visible for `rtl8723bu`, driven by C2H BT info and hard-coded coexistence table / PS-TDMA recipes.

Risks and maintenance hotspots:
- The file is full of undocumented magic values and vendor-derived sequences; correctness depends on exact ordering and timing.
- Read helpers log `len` but otherwise do not validate short/failed `usb_control_msg()` results before returning buffered data; callers may observe stale/undefined values on I/O failure.
- Many state transitions are chip-conditional (`RTL8192E`, `RTL8710B`, `RTL8188F`, etc.); regressions are easy when changing shared paths.
- RX/TX concurrency is nontrivial: URB pools, queue stop/wake thresholds, delayed work, and shutdown races rely on careful anchoring and locking.
- Rate control is split: mostly firmware-driven, except explicit driver-side refresh/report handling and RTL8188E-specific paths.
- Probe/init is monolithic; failures midway depend on `goto` cleanup and implicit assumptions about partially initialized state.

Study notes:
- Read this file top-down as layered subsystems: register access -> firmware/init -> MAC/PHY/RF config -> mac80211 ops -> RX/TX -> coexistence/probe.
- To understand chip differences, follow every `priv->fops->...` call site in this file; that is where per-chip behavior branches out.
- For datapath work, focus on `rtl8xxxu_tx()`, `rtl8xxxu_fill_txdesc_v1/v2/v3()`, `rtl8xxxu_parse_rxdesc16/24()`, and the URB lifecycle helpers.
- For bring-up/debug, the most important sequences are `rtl8xxxu_probe()`, `rtl8xxxu_init_device()`, `rtl8xxxu_start()`, and `rtl8xxxu_stop()`.
- For RF issues, the calibration helpers and the init tables are the critical evidence; treat them as hardware programming scripts rather than ordinary algorithmic code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.h`
- Purpose: declaration-only header for RTL8822C register/programming tables consumed elsewhere during MAC/BB/RF/power-calibration setup.
- Important symbols: `rtw8822c_mac_tbl`, `agc_tbl`, `bb_tbl`, per-path RF tables, TX power limit tables, DPK-related AFE/MAC-BB tables, and `array_mp_cal_init_tbl`.
- Dependencies: all symbols are `extern const struct rtw_table`; actual table contents live in other translation units and must match `struct rtw_table` layout from the driver core.
- Integration role: chip-specific init code can select these tables through `rtw_chip_info` without embedding large static arrays in operational code.
- Risks/study notes: this file gives names only; behavior depends entirely on unseen definitions and on correct pairing with RTL8822C hardware revisions.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822ce.c`
- Purpose: minimal PCI module wrapper for RTL8822CE devices.
- Important symbols: `rtw_8822ce_id_table` maps PCI IDs `0xC822` and `0xC82F` to `&rtw8822c_hw_spec`; `rtw_8822ce_driver` binds core PCI hooks `rtw_pci_probe/remove/shutdown` and PM/error handlers.
- Dependencies: Linux PCI/module APIs plus shared rtw88 PCI core in `pci.h` and chip definition in `rtw8822c.h`.
- Integration role: transports generic RTL8822C core logic onto PCIe by supplying bus IDs and the hardware-spec pointer via `driver_data`.
- Risks/study notes: no local device quirks; any transport/chip mismatch must be handled by shared PCI core or `rtw8822c_hw_spec`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822cs.c`
- Purpose: SDIO module wrapper for RTL8822CS.
- Important symbols: `rtw_8822cs_id_table` exposes one Realtek SDIO ID with `driver_data = &rtw8822c_hw_spec`; `rtw_8822cs_driver` wires probe/remove/shutdown and `rtw_sdio_pm_ops`.
- Dependencies: Linux SDIO/MMC APIs, shared SDIO transport (`sdio.h`), common driver state (`main.h`), and chip description (`rtw8822c.h`).
- Integration role: enables the generic SDIO core to instantiate RTL8822C hardware over SDIO.
- Risks/study notes: very thin glue; all substantive behavior lives in `sdio.c` and the common chip tables.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822cu.c`
- Purpose: USB module wrapper for RTL8822CU-class USB IDs, including a few rebadged vendors.
- Important symbols: `rtw_8822cu_id_table` lists several Realtek VID/PID pairs plus Linksys `0x13b1:0x0043` and D-Link `0x2001:0x3329`; all point to `&rtw8822c_hw_spec`.
- Dependencies: Linux USB/module APIs, common USB transport (`usb.h`), shared main state, and RTL8822C chip spec.
- Integration role: feeds the common USB probe path through a trivial local `rtw8822cu_probe()` wrapper.
- Risks/study notes: interface match is `0xff/0xff/0xff`; broad matching increases dependence on the ID table being correct for vendor rebrands.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw88xxa.c`
- Purpose: shared implementation for older 8821A/8811A/8812A-class USB-oriented chips, covering efuse parsing, power sequencing, RF/BB bring-up, channel/band switching, PHY stats, TX power, false-alarm accounting, IQK helpers, and thermal power tracking.
- Important symbols: exported entry points include `rtw88xxa_efuse_grant`, `rtw88xxa_read_efuse`, `power_on/off`, `phy_read_rf`, `set_channel`, `query_phy_status`, `set_tx_power_index`, `false_alarm_statistics`, IQK helpers, `phy_pwrtrack`, and `phy_cck_pd_set`. Key internal helpers are `rtw8812a_read_amplifier_type`, `rtw8812a_read_rfe_type`, `rtw88xxau_hw_reset`, LLT init, queue/page setup, band/RFE switching, and PHY BB/RF config.
- Dependencies: heavy use of register/mask macros from `reg.h`, common device state (`struct rtw_dev`, `rtw_hal`, `rtw_efuse`), PHY/BT coexistence/security/debug helpers, firmware download, HCI abstraction, and chip tables provided through `rtw_chip_info`.
- Integration role: this is the chip-family core used by transport-specific wrappers; it converts efuse bits and chip metadata into live MAC/BB/RF programming and runtime PHY maintenance.
- Risks: many hard-coded magic register values and path/band heuristics; behavior is sensitive to chip ID, cut version, HCI type, and efuse content. Some branches explicitly return `-EOPNOTSUPP` for non-USB efuse MAC extraction, so support matrix is intentionally partial.
- Study notes: track the call graph from `rtw88xxa_power_on()` first, then `rtw88xxa_set_channel()`, then `rtw88xxa_read_efuse()`. Those three explain most register programming and reveal how table-driven setup and runtime tuning interact.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw88xxa.h`
- Purpose: declarations and packed ABI layouts needed by `rtw88xxa.c`.
- Important symbols: packed efuse maps `rtw8821au_efuse`, `rtw8812au_efuse`, and union-bearing `rtw88xxa_efuse` with `static_assert(sizeof(...) == 512)`; `rtw_jaguar_phy_status_rpt` plus many bitfield macros for PHY parsing; exported prototypes for the shared xxA functions.
- Dependencies: `asm/byteorder.h`, `reg.h`, and opaque core types from other headers.
- Integration role: locks down efuse/PHY report memory layouts used when casting raw firmware/hardware buffers.
- Risks/study notes: correctness depends on exact packing and endianness; the `static_assert` is the critical guardrail for efuse ABI drift.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rx.c`
- Purpose: common RX-side bookkeeping and RX descriptor interpretation.
- Important symbols: `rtw_rx_stats()` counts unicast data bytes/packets globally and per-vif; `rtw_rx_query_rx_desc()` parses `struct rtw_rx_desc` into `rtw_rx_pkt_stat`; `rtw_update_rx_freq_from_ie()` fixes scan-channel attribution from beacon/probe-response IEs.
- Dependencies: mac80211 header/status types, PHY-status callback via `rtwdev->chip->ops->query_phy_status`, firmware feature checks, and vif/station iteration helpers from `util.h`.
- Integration role: bridges raw hardware RX metadata into mac80211 `ieee80211_rx_status`, plus internal EWMA tracking for RSSI/SNR/EVM and per-station average RSSI.
- Risks: pointer arithmetic depends on descriptor size, driver-info size, and shift fields being trustworthy; invalid descriptor content can skew header parsing, though bad rates are clamped.
- Study notes: `rtw_rx_fill_rx_status()` and `rtw_rx_addr_match()` are where hardware metadata begins affecting mac80211 semantics and in-driver signal statistics.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rx.h`
- Purpose: RX descriptor layout and public RX helper declarations.
- Important symbols: `enum rtw_rx_desc_enc`, packed `struct rtw_rx_desc`, bitfield macros for words `w0`..`w5`, and inline `rtw_update_rx_freq_for_invalid()`.
- Dependencies: Linux bitfield helpers and the shared device/stat types referenced by function prototypes.
- Integration role: gives all HCIs/common RX code a single descriptor ABI.
- Risks/study notes: descriptor parsing assumes these masks match firmware/hardware exactly; the inline invalid-channel fix only runs when `pkt_stat->channel_invalid` is set upstream.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sar.c`
- Purpose: common SAR power-limit storage, translation, and cfg80211 application.
- Important symbols: `rtw_query_sar()`, `rtw_set_sar_specs()`, internal `rtw_apply_sar()`, `rtw_sar_to_phy()`, static `rtw_common_sar_freq_ranges`, and exported `rtw_sar_capa`.
- Dependencies: current tx-power bases in `rtw_hal`, chip power granularity fields (`txgi_factor`, `max_power_index`), cfg80211 SAR APIs, and `rtw_phy_set_tx_power_level()`.
- Integration role: converts userspace SAR constraints from quarter-dBm cfg80211 units into per-path/per-rate offsets stored in `hal->sar`, then reapplies power tables for the current channel.
- Risks: only `RTW_SAR_SOURCE_COMMON` is implemented; source switching is rejected once another source is active. Frequency ranges intentionally omit `RTW_SAR_BAND_2`, leaving an apparent sparse band index layout.
- Study notes: the main subtlety is `rtw_sar_to_phy()` subtracting per-band base power, so stored values are relative limits, not absolute dBm.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sar.h`
- Purpose: small SAR API header.
- Important symbols: `RTW_COMMON_SAR_FCT` documents cfg80211 SAR unit scaling, `struct rtw_sar_arg`, `rtw_sar_capa`, and function prototypes.
- Dependencies: `main.h` for core types and cfg80211 declarations.
- Integration role: shared interface between regulatory/cfg80211 paths and transmit-power code.
- Risks/study notes: header is intentionally minimal; the factor comment is important because all SAR conversions depend on it.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sdio.c`
- Purpose: SDIO HCI implementation, including register I/O, indirect access, IRQ handling, RX/TX FIFO movement, deep power-save gating, and SDIO probe/remove lifecycle.
- Important symbols: direct/indirect register access helpers (`rtw_sdio_read8/16/32`, `write8/16/32`, `rtw_sdio_indirect_*`), FIFO TX/RX paths (`rtw_sdio_write_port`, `rtw_sdio_rxfifo_recv`), interrupt handler `rtw_sdio_handle_interrupt`, HCI ops table `rtw_sdio_ops`, and exported lifecycle hooks `rtw_sdio_probe/remove/shutdown`.
- Dependencies: Linux SDIO/MMC host APIs, workqueues/SKB queues, common TX/RX helpers, firmware/C2H handling, chip page-size/CPU-type knowledge, and power-save logic.
- Integration role: this is the SDIO transport backend used by chips such as RTL8822CS; it adapts generic core read/write/TX/RX operations onto SDIO function 1 semantics.
- Risks: many concurrency-sensitive host-claim decisions rely on `irq_thread == current`; indirect I/O has timeout/retry behavior and power-off exceptions for 8822C. RX draining deliberately continues after read errors to keep card buffer state sane.
- Study notes: understand `rtw_sdio_use_direct_io()` and the split between direct bus-space access and indirect register windows first; that explains most SDIO-specific complexity.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sdio.h`
- Purpose: SDIO register map, transport constants, SDIO-private state, and exported transport hooks.
- Important symbols: address-domain constants (`SDIO_LOCAL_OFFSET`, `WLAN_IOREG_OFFSET`), host interrupt/status bits, indirect register config bits, TXFF command-address encodings, `struct rtw_sdio`, `struct rtw_sdio_tx_data`, and `rtw_sdio_is_sdio30_supported()`.
- Dependencies: Linux SDIO forward declarations, SKB/workqueue types, and core constants such as `RTK_MAX_TX_QUEUE_NUM`.
- Integration role: provides the ABI contract between generic core code and `sdio.c`.
- Risks/study notes: many offsets encode bus domains into upper address bits; misusing raw vs bus-formatted addresses would break register access.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sec.c`
- Purpose: hardware CAM/security-engine management.
- Important symbols: `rtw_sec_get_free_cam()`, `rtw_sec_write_cam()`, `rtw_sec_clear_cam()`, `rtw_sec_cam_pg_backup()`, and `rtw_sec_enable_sec_engine()`.
- Dependencies: shared security state `rtw_sec_desc`, CAM bookkeeping bitmaps, mac80211 key/station types, and raw register I/O.
- Integration role: installs per-station or group keys into hardware content-addressable memory and enables hardware encrypt/decrypt behavior.
- Risks: CAM layout is written word-by-word with fixed slot semantics; `default_key_search` changes free-slot selection by reserving entries 0..3 for default/group keys. `rtw_sec_clear_cam()` only zeros the first CAM word explicitly, so full hardware clear behavior depends on CAM semantics.
- Study notes: `rtw_sec_write_cam()` shows the hardware entry packing order and is the key function to inspect when debugging cipher/type mismatches.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sec.h`
- Purpose: security register/mask definitions and public CAM API.
- Important symbols: register addresses `RTW_SEC_CMD_REG`, `WRITE_REG`, `READ_REG`, `CONFIG`; control bits for write enable, polling, default-key use, TX/RX decrypt, and engine enable.
- Dependencies: core security structures from unseen headers and the generic register access layer.
- Integration role: shared constants used by `sec.c` and callers enabling security.
- Risks/study notes: CAM entry shift and default-key count are hardware policy assumptions; callers must align with them.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/tx.c`
- Purpose: common TX descriptor filling, per-packet metadata derivation, TX report tracking, reserved-page/H2C SKB construction, and mac80211 TXQ draining.
- Important symbols: `rtw_tx_fill_tx_desc()`, `rtw_tx_pkt_info_update()`, `rtw_tx()`, `rtw_tx_report_enqueue/handle`, reserved-page builders, queue helpers `rtw_txq_*`, and mapping helpers `rtw_tx_ac_to_hwq()` / `rtw_tx_queue_mapping()`.
- Dependencies: mac80211 TX info/queue APIs, chip descriptor sizes and ops, DM fixed-rate state, station capabilities (HT/VHT/MCS), HCI `tx_write`/`tx_kick_off`, and firmware TX-report C2H parsing.
- Integration role: converts mac80211 frames into hardware descriptors and HCI submissions, while maintaining per-packet sequencing/reporting and basic statistics.
- Risks: rate selection is optimistic/highest-capability unless fixed by DM or management rules; TX report purge is timer-based and drops queued report waiters wholesale on timeout.
- Study notes: separate mental models are needed for immediate `rtw_tx()` submission and deferred mac80211 TXQ flow via `__rtw_tx_work()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/tx.h`
- Purpose: TX descriptor ABI, queue-select enum, and TX helper declarations.
- Important symbols: packed `struct rtw_tx_desc`, bit masks for words `w0`..`w9`, `enum rtw_tx_desc_queue_select`, exported TX APIs, and inline checksum helpers `fill_txdesc_checksum_common()` / `rtw_tx_fill_txdesc_checksum()`.
- Dependencies: chip-specific checksum implementation via `chip->ops->fill_txdesc_checksum`.
- Integration role: one shared descriptor definition for all HCI backends and chip families.
- Risks/study notes: checksum logic explicitly zeroes `w7` checksum bits before XORing 16-bit words; transport-specific aggregation code may also update `w7` DMA aggregation count first.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/usb.c`
- Purpose: USB HCI implementation for rtw88, including control-register access, firmware page download, endpoint parsing, TX aggregation, RX URB management, optional USB2-to-USB3 mode switching, and transport lifecycle.
- Important symbols: module parameter `switch_usb_mode`, control-access helpers `rtw_usb_read/write*`, firmware downloader `rtw_usb_write_firmware_page`, endpoint mapper `rtw_usb_parse`, TX aggregation path `rtw_usb_tx_agg_skb`, RX pipeline (`rtw_usb_read_port_complete`, `rtw_usb_rx_handler`, resubmit logic), USB3 mode switching helpers, and exported `rtw_usb_probe/disconnect`.
- Dependencies: Linux USB core, URBs, workqueues/SKB queues, common TX/RX helpers, chip-specific endpoint queue mapping through `rqpn_table`, and PHY/interface parameter tables from chip info.
- Integration role: transport backend for USB Realtek chips such as 8822CU and older xxA devices; it translates generic HCI ops into USB control/bulk traffic.
- Risks: TX code does not check the return value of `rtw_usb_write_port()` in the aggregated path before returning success; USB3 switching intentionally causes disconnect/re-enumeration and is gated by efuse/module parameter/chip family. RX path must parse multiple packets packed into one bulk buffer.
- Study notes: understand the distinction between control-path register I/O and bulk data-path TX/RX. The endpoint mapping derived from `rqpn_table` is central to queue behavior.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/usb.h`
- Purpose: USB transport constants, private structs, and exported entry points.
- Important symbols: vendor/control constants, RX/TX buffer sizes, endpoint limits, `struct rx_usb_ctrl_block`, `struct rtw_usb_tx_data`, `struct rtw_usb`, and `rtw_usb_get_tx_data()`.
- Dependencies: URB/SKB/workqueue/mac80211 types and core `struct rtw_dev`.
- Integration role: shared ABI between the USB transport implementation and generic TX-report bookkeeping.
- Risks/study notes: `TX_DESC_QSEL_MAX` bounds `qsel_to_ep`; mismatched queue-select values from caller code would surface as `-EINVAL`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/util.c`
- Purpose: assorted common helpers for hardware polling, LTE coexistence register access, register restore, rate decoding, and safe iteration over stations/vifs.
- Important symbols: `check_hw_ready()`, `ltecoex_read_reg()`, `ltecoex_reg_write()`, `rtw_restore_reg()`, `rtw_desc_to_mcsrate()`, `rtw_iterate_stas()`, and `rtw_iterate_vifs()`.
- Dependencies: chip LTE coexistence address tables, generic register I/O, mac80211 atomic iteration APIs, and device mutex ownership for the non-atomic collector-based iterators.
- Integration role: utility layer used broadly by coexistence, PHY, WOW, and other management code.
- Risks: `rtw_desc_to_mcsrate()` leaves `nss=0` for legacy HT MCS ranges instead of deriving stream count from MCS index; callers must interpret that convention correctly.
- Study notes: the two-stage vif/sta iterators exist to avoid holding atomic iteration context while executing arbitrary callbacks.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/util.h`
- Purpose: lightweight utility header exposing iteration macros/functions and BSSID extraction helper.
- Important symbols: atomic iteration macros delegating to mac80211, function prototypes for mutex-protected iteration, and inline `get_hdr_bssid()`.
- Dependencies: mac80211 APIs and 802.11 header helpers.
- Integration role: common convenience layer used throughout RX/WOW and management paths.
- Risks/study notes: `get_hdr_bssid()` only handles ToDS/FromDS selection at the standard three-address level; it does not special-case four-address frames beyond that simple logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/wow.c`
- Purpose: Wake-on-WLAN orchestration for rtw88, spanning wake-reason reporting, pattern CAM programming, WOW firmware mode entry/exit, reserved-page swaps, security/type propagation, and power-save transitions.
- Important symbols: wake-reason reporter `rtw_wow_show_wakeup_reason()`, pattern CAM writers and CRC generator, firmware start/stop and swap helpers, power-save entry/leave helpers, `rtw_wow_suspend()`, and `rtw_wow_resume()`.
- Dependencies: firmware command layer, reserved-page management, key iteration, coexistence with HCI setup/start/stop, RX DMA/BB control registers, cfg80211 WOWLAN structures, and common iterator helpers.
- Integration role: coordinates the transition between normal firmware/runtime operation and low-power WOW firmware handling for either linked STA mode or no-link PNO mode.
- Risks: current pattern-match reporting does not preserve firmware pattern index; WOW only supports one STA vif, selected by iteration order. Multiple paths assume `wow_vif` is valid once wakeups are set.
- Study notes: the sequence is `set wakeups -> leave normal PS -> swap WOW FW -> program reserved pages/patterns -> start WOW`; resume does the reverse with explicit wake-reason reporting.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/wow.h`
- Purpose: WOWLAN enums, small helper structs, inline state predicates, and public suspend/resume declarations.
- Important symbols: `enum rtw_wow_pattern_type`, `enum rtw_wake_reason`, key/media iterator data structs, and inline `rtw_wow_mgd_linked()` / `rtw_wow_no_link()`.
- Dependencies: `struct rtw_dev`, `struct rtw_vif`, and network-type values from common headers.
- Integration role: shared contract for WOW implementation and callers.
- Risks/study notes: the inline helpers dereference `rtwdev->wow.wow_vif` unconditionally, so callers must ensure it is set first.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/Kconfig`
- Purpose: Kconfig menu for the newer `rtw89` 802.11ax/11be driver family.
- Important symbols/configuration: top-level `RTW89`; transport configs `RTW89_PCI` and `RTW89_USB`; chip configs for 8851/8852/8922 variants; debug toggles `RTW89_DEBUGMSG` and `RTW89_DEBUGFS`; `RTW89_CORE` selects `WANT_DEV_COREDUMP`.
- Dependencies: `MAC80211` globally, plus `PCI`, `USB`, and `CFG80211_DEBUGFS` where relevant.
- Integration role: controls which objects from the accompanying `Makefile` are built and which transport/chip modules are exposed to users.
- Risks/study notes: many device configs are plain tristates with hidden companion symbols; build correctness depends on the `select` relationships here matching the object graph in `Makefile`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/Makefile`
- Purpose: object composition for the `rtw89` family.
- Important symbols/configuration: `rtw89_core.o` aggregates major subsystems; `wow.o` is included only under `CONFIG_PM`; per-chip modules (`rtw89_8851b.o`, `rtw89_8852a.o`, etc.) pull in chip tables/RFK code; transport modules `rtw89_pci.o` and `rtw89_usb.o`.
- Dependencies: entirely driven by Kconfig symbols such as `CONFIG_RTW89_CORE`, `CONFIG_RTW89_8852C`, `CONFIG_RTW89_USB`, and `CONFIG_RTW89_DEBUG`.
- Integration role: defines the link-time modularization boundary between core, transport, and chip-specific pieces.
- Risks/study notes: `rtw89_usb` currently builds only `usb.o`, so any USB support assumptions must be checked against that single implementation unit.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/acpi.c`
- Purpose: ACPI policy ingestion for `rtw89`, including DSM evaluation, RTAG parsing, and substantial SAR/geo-SAR normalization and table recognition logic.
- Important symbols: generic object flattener `rtw89_acpi_traversal_object()`, DSM evaluators for scalar and policy-buffer outputs, `rtw89_acpi_evaluate_rtag()`, SAR subband converters, normalization helpers for HP/RT formats, recognition table `rtw89_acpi_sar_recs[]`, and top-level `rtw89_acpi_evaluate_sar()`.
- Dependencies: Linux ACPI/UUID APIs, many packed ACPI-policy structs from unseen `acpi.h`, debug/hex-dump helpers, and rtw89 SAR/regulatory enums and structures.
- Integration role: translates firmware/platform ACPI data into internal SAR tables and policy structures used by regulatory/power subsystems, including dynamic indicator support.
- Risks: this file is highly ABI-sensitive to OEM ACPI buffer formats and signatures; many branches reject unexpected object types, lengths, signatures, or table IDs. Dynamic SAR indicator logic also silently falls back to table 0 on invalid selector values.
- Study notes: there are two layers of parsing: generic ACPI object flattening for named methods like `RTAG`/static SAR methods, and DSM-specific typed parsing for policy buffers. The SAR recognition path is the densest part and is worth tracing separately from the simpler DSM helpers.

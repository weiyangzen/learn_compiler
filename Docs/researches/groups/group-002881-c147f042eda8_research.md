## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/debug.c`
- Purpose: implements `rtw88` debugfs nodes under `CONFIG_RTW88_DEBUGFS` and runtime debug printing under `CONFIG_RTW88_DEBUG`.
- Core data model: `struct rtw_debugfs_priv` stores `rtwdev`, per-node read/write callbacks, and a union for node-specific state (`cb_data`, RF args, register read args, reserved-page args, DM-cap bit). `struct rtw_debugfs` is a fixed manifest of all exposed debugfs entries.
- Important entrypoints: `rtw_debugfs_init()` clones `rtw_debugfs_templ`, creates `rtw88/` under `wiphy->debugfsdir`, and registers nodes via `rtw_debugfs_add_*`; `rtw_debugfs_deinit()` just frees the duplicated template; `rtw_dbg()` prints masked debug logs when `CONFIG_RTW88_DEBUG` is enabled.
- Exposed functionality: MAC/BB page dumps, arbitrary MAC/BB register read/write, RF read/write/dump, firmware H2C injection, fixed-rate override, CAM dump, reserved-page FIFO dump, PHY/coex/adaptivity state, firmware crash trigger, lowest-rate forcing, and DM capability toggles.
- Dependencies: heavy use of HCI register helpers (`rtw_read*`, `rtw_write*`, `rtw_read_rf`, `rtw_write_rf`), firmware FIFO dumping (`rtw_fw_dump_fifo()`), coexistence helpers, PHY adaptivity, security CAM registers, and `rtwdev->dm_info` / `hal` / `stats`.
- Concurrency/integration: several paths correctly lock `rtwdev->mutex` around RF, CAM, coexistence, reserved-page, and firmware-touching operations, but some plain register accesses and state writes are unlocked because debugfs is meant for diagnostics/manual override.
- Risks: debugfs writes accept raw addresses/values and can directly mutate MAC/BB/RF state; `fw_crash` intentionally triggers recovery; `dm_cap` uses inverted semantics (`dm_flags & BIT(bit)` means disabled, shown with `-`); input validation is minimal beyond simple parsing and length checks.
- Study notes: the macro-built template (`rtw_debug_priv_*`) is the key to understanding node registration; `file_ops_single_rw` nodes use seq_file state for readback after prior write, while pure write nodes use `file_ops_common_write`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/debug.h`
- Purpose: public debug/debugfs interface and debug-mask definitions.
- Important symbols: `enum rtw_debug_mask` defines log categories (`RTW_DBG_FW`, `RTW_DBG_COEX`, `RTW_DBG_HW_SCAN`, `RTW_DBG_DEBUGFS`, etc.) plus `RTW_DBG_ALL`.
- Configuration gates: `CONFIG_RTW88_DEBUGFS` exposes real declarations for `rtw_debugfs_init()`, `rtw_debugfs_deinit()`, and `rtw_debugfs_get_simple_phy_info()`; otherwise they compile to no-ops. `CONFIG_RTW88_DEBUG` similarly switches `rtw_dbg()` and `rtw_dbg_is_enabled()`.
- Dependencies: expects global `rtw_debug_mask` and `struct rtw_dev`/`struct seq_file` from other headers; logging macros wrap kernel `dev_info/dev_warn/dev_err`.
- Integration role: this header is the compile-time boundary that lets other driver files call debug helpers without sprinkling local `#ifdef`s.
- Risks/study notes: `rtw_dbg_is_enabled()` ignores `rtwdev` and only checks the global mask; the `rtw_info`/`rtw_warn`/`rtw_err` macros are always active, unlike `rtw_dbg()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/efuse.c`
- Purpose: reads physical efuse contents, reconstructs the logical efuse map, and hands the parsed map to chip-specific decoding.
- Parsing model: efuse uses 1-byte or 2-byte headers plus per-word enable bits. Helpers/macros decode block index and logical offsets; `rtw_dump_logical_efuse_map()` walks the raw bytes and fills a `0xff`-initialized logical map.
- Hardware access: `rtw_dump_physical_efuse_map()` enables efuse access, switches to Wi-Fi bank, disables the 2.5V LDO via `chip->ops->cfg_ldo25()`, then reads every physical byte through `REG_EFUSE_CTRL` polling.
- Public API: `rtw_read8_physical_efuse()` performs single-byte physical reads with `read_poll_timeout`; `rtw_parse_efuse_map()` allocates maps, dumps physical data, reconstructs logical data, then calls `chip->ops->read_efuse()`.
- Dependencies: HCI register helpers, `rtw_chip_efuse_grant_on/off()`, chip ops, efuse sizing fields in `rtwdev->efuse`, and debug logging from `debug.h`.
- Risks: parser bounds-checks both physical and logical indices, but malformed efuse still returns `-EINVAL`; physical dump busy-loops up to 1,000,000 microsecond delays per byte on failure path; memory allocation failure aborts parsing early.
- Study notes: the split between generic map reconstruction and chip-specific semantic decoding (`read_efuse`) is the main architectural seam.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/efuse.h`
- Purpose: efuse-related constants, bitfield extractors, and public prototypes.
- Important symbols: hardware-capability constants (`EFUSE_HW_CAP_PTCL_VHT`, `EFUSE_HW_CAP_SUPP_BW80`, etc.), `EFUSE_READ_FAIL`, and `GET_EFUSE_HW_CAP_*` macros that read little-endian fields from the raw efuse capability blob.
- Dependencies: relies on `le32_get_bits`, `GENMASK`, and the raw byte layout of the hardware capability structure.
- Integration role: shared contract between generic efuse code and chip-specific efuse consumers.
- Risks/study notes: `GET_EFUSE_HW_CAP_*` macros do pointer arithmetic on `(__le32 *)`; callers must pass a correctly aligned/raw capability buffer matching the expected on-wire layout.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/fw.c`
- Purpose: central firmware control path: C2H/H2C messaging, reserved-page construction/download, scan offload, WoW/NLO helpers, FIFO dumping, adaptivity control, and assorted firmware feature integrations.
- C2H handling: `rtw_fw_c2h_cmd_rx_irqsafe()` fast-paths a few interrupt-safe events (`BT_MP_INFO`, `WLAN_RFON`, `SCAN_RESULT`) and queues the rest; `rtw_fw_c2h_cmd_handle()` processes queued commands under `rtwdev->mutex`, dispatching BT/coex, beacon filter, RA report, adaptivity, HALMAC ext events, and scan notifications.
- H2C sending: two paths exist. Register mailboxes use `rtw_fw_send_h2c_command_register()` / `rtw_fw_send_h2c_command()` and poll `REG_HMETFR`; packetized offload H2Cs use `rtw_fw_send_h2c_packet()` with sequence numbering and `rtw_hci_write_data_h2c()`.
- Reserved pages: code builds per-vif `struct rtw_rsvd_page` lists, materializes beacon/NULL/probe/NLO/channel/LPS payloads, optionally prepends TX descriptors, packs them page-aligned into a single buffer, downloads it to firmware, then re-downloads the beacon so its TX descriptor is correct. This is a major integration point with power-save, WoW, scan offload, and beaconing.
- Scan offload: `rtw_hw_scan_start()` snapshots scan context and prepares MAC state; probe requests are synthesized per SSID/band, written into reserved firmware pages, channel lists are serialized into compact firmware format, and `rtw_fw_set_scan_offload()` programs the offload H2C. Completion/abort/channel-switch notifications flow back through C2H handlers.
- WoW/power/coex helpers: includes keepalive, disconnect decision, WoWLAN, AOAC, remote wake, NLO info, BT query/control, RSSI/RA/WL-phy updates, default-port config, adaptivity H2C, and channel-info notifications.
- FIFO access: `rtw_fw_dump_fifo()` validates alignment/support/range, then reads firmware FIFOs page-by-page through packet-buffer debug registers. Debugfs reserved-page dumping in `debug.c` depends on this.
- Dependencies: broad coupling to `main.h`, `tx.h`, `sec.h`, `coex.h`, `ps.h`, `phy.h`, `mac.h`, `wow.h`, mac80211 skb builders, cfg80211 bitrate helpers, and HCI register/H2C write hooks.
- Risks: many flows assume `rtwdev->mutex` is held (`lockdep_assert_held` in send/write helpers); reserved-page sizing/page accounting is easy to break and firmware-layout dependent; first reserved page must be beacon or dummy; scan offload and NLO rely on reserved-page locations staying consistent; several firmware commands silently no-op if feature bits are absent.
- Study notes: the file has three main subsystems worth tracing separately: C2H dispatch, reserved-page lifecycle, and scan offload. `fw.h` supplies the wire-format macros that make the byte packing readable.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/fw.h`
- Purpose: firmware ABI header defining C2H/H2C IDs, packed message structs, reserved-page types, firmware feature flags, firmware headers, scan/beacon constants, and bitfield packing/unpacking macros.
- Important symbols: `H2C_PKT_SIZE/H2C_PKT_HDR_SIZE`, `enum rtw_c2h_cmd_id`, `enum rtw_rsvd_packet_type`, `enum rtw_fw_feature`, `struct rtw_c2h_cmd`, `struct rtw_h2c_cmd`, `struct rtw_rsvd_page`, `struct rtw_fw_hdr`, `struct rtw_fw_hdr_legacy`.
- ABI/config role: every firmware message in `fw.c` is constructed by the `SET_*` macros here; every parsed C2H/report uses `GET_*` macros here. This is the driver-visible firmware protocol definition.
- Dependencies: requires endian/bitfield helpers (`le32p_replace_bits`, `u8p_replace_bits`, `le32_get_bits`, `GENMASK`, etc.) and shared driver structs (`rtw_dev`, `rtw_vif`, `rtw_fw_state`).
- Integration role: bridges low-level firmware transport and higher-level driver logic for scan offload, WoW, RA, adaptivity, reserved packets, and firmware download metadata.
- Risks: macros encode fixed byte/bit layouts directly into raw buffers; any firmware format mismatch will corrupt commands without type safety. Several enum values are magic protocol numbers, so compatibility depends on matching firmware generation.
- Study notes: for any `fw.c` routine, the quickest way to decode its payload is to map each `SET_*`/`GET_*` call back to this header.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/hci.h`
- Purpose: abstracts PCI/USB/SDIO host-controller operations and provides inline register/helper wrappers used across the driver.
- Core interface: `struct rtw_hci_ops` covers TX enqueue/kickoff, queue flushing, setup/start/stop, power-save transitions, interface config, firmware page/data writes, and raw register I/O.
- Inline helpers: `rtw_hci_*` wrappers dispatch into ops; `rtw_read*` / `rtw_write*` and `*_set` / `*_clr` / `*_mask` provide common register manipulation; `rtw_read_rf` / `rtw_write_rf` route RF access through chip ops and assert `rtwdev->mutex` is held.
- Dependencies: assumes `rtwdev->hci.ops`, `rtwdev->chip->ops`, and `rtwdev->hw` are initialized; used pervasively by `efuse.c`, `fw.c`, `mac.c`, and debug code.
- Integration role: this is the lowest common software I/O layer above bus-specific implementations.
- Risks: most wrappers do no NULL checking except a few optional ops; register-mask helpers assume nonzero masks and alignment (`rtw_write32_mask()` warns on unaligned addresses).
- Study notes: understanding these helpers is necessary to distinguish bus-level I/O (`hci.ops`) from chip-level RF semantics (`chip->ops`).

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/led.c`
- Purpose: optional LED integration for `CONFIG_RTW88_LEDS`, exposing a mac80211 throughput-triggered LED and chip-specific brightness control.
- Important functions: `rtw_led_init()` registers `rtw88-<devname>` as a `led_classdev`, installs a fixed throughput-to-blink table via `ieee80211_create_tpt_led_trigger()`, and enables `brightness_set_blocking = rtw_led_set`; `rtw_led_deinit()` forces LED off then unregisters.
- Dependencies: requires `chip->ops->led_set` to exist; uses mac80211 LED trigger support and Linux LED class registration.
- Integration role: thin wrapper that connects generic LED infrastructure to chip callbacks, guarded entirely by runtime availability of `led_set`.
- Risks: no error recovery beyond logging failed registration; LED operations execute under `rtwdev->mutex`, so chip LED callbacks must not deadlock or sleep incorrectly.
- Study notes: copyright year is `2025`, unlike most older files here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/led.h`
- Purpose: small configuration-gated LED API surface.
- Configuration: under `CONFIG_RTW88_LEDS`, exports `rtw_led_init()` and `rtw_led_deinit()`; otherwise both compile to empty inline stubs.
- Integration role: keeps LED support optional without forcing callers to guard their call sites.
- Study notes: no extra types or constants live here; all behavior is in `led.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac.c`
- Purpose: low-level MAC/power/firmware-download/FIFO initialization logic for the chipset, including reserved-page memory layout and queue configuration.
- Channel/MAC setup: `rtw_set_channel_mac()` programs subchannel selection, RF mode width, MAC clocks, and CCK checking based on channel/bandwidth, with a simplified path for legacy `8051` firmware CPUs.
- Power sequencing: `rtw_mac_pre_system_cfg()`, `rtw_pwr_seq_parser()`, and `rtw_mac_power_switch()` execute chip-provided power command tables filtered by HCI type and cut version, including SDIO/PCIe-specific wake handling and polling retries.
- Firmware download: supports both modern DDMA-based multi-memory download (`__rtw_download_firmware`) and legacy paged download (`__rtw_download_firmware_legacy`). The modern path validates firmware size, backs up queue registers, resets platform state, downloads DMEM/IMEM/EMEM with checksum tracking, validates readiness, then reinitializes HCI state.
- TX/RX FIFO setup: `rtw_set_trx_fifo_info()` computes reserved/ac/public page regions; `priority_queue_cfg()` and `txdma_queue_mapping()` configure per-bus page tables and DMA queue mapping; `init_h2c()` initializes the H2C circular queue in reserved memory.
- Queue flushing: `rtw_mac_flush_queues()` translates mac80211 AC queues to hardware priority queues and polls until reserved pages are free, emitting debug logs on timeout when `drop == false`.
- Dependencies: chip tables/ops (`pwr_on_seq`, `rqpn_table`, `page_table`, `prioq_addrs`), HCI type/capabilities, firmware constants from `fw.h`, SDIO helpers, and generic register helpers from `hci.h`.
- Risks: many paths are bus- and chip-generation-specific; reserved-page accounting must stay consistent with `fw.c`; firmware download has many magic register sequences and limited recovery beyond toggling bits and returning errors.
- Study notes: the file is easiest to read in four slices: power-on, firmware download, TX/RX FIFO setup, and queue flushing.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac.h`
- Purpose: public MAC-layer constants and function declarations.
- Important symbols: FIFO/memory sizing constants (`C2H_PKT_BUF`, `REPORT_BUF`, reserved-page counts), OCP base addresses for ROM/IMEM/DMEM/EMEM, and `cut_version_to_mask()`.
- Integration role: shared contract for power sequencing, firmware download, MAC init, queue flushing, FIFO info, and DDMA-to-firmware helpers implemented in `mac.c`.
- Study notes: constants here are directly consumed by firmware download and reserved-page layout code, so changes have cross-file impact with `fw.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac80211.c`
- Purpose: implements the driver’s `struct ieee80211_ops` glue layer between mac80211/cfg80211 and the core `rtw88` device logic.
- TX/control path: `rtw_ops_tx()` and `rtw_ops_wake_tx_queue()` feed the internal TX scheduler; `rtw_ops_flush()` flushes both HCI and MAC queues under mutex; AMPDU and AMSDU decisions are handled in `rtw_ops_ampdu_action()` and `rtw_ops_can_aggregate_in_amsdu()`.
- Interface lifecycle: `rtw_ops_add_interface()` allocates a MAC ID and hardware port, initializes txq/reserved-page lists, selects `net_type`/beacon control by vif type, and writes port config; `rtw_ops_remove_interface()` reverses that; `rtw_ops_change_interface()` recreates the vif.
- BSS/station integration: `rtw_ops_bss_info_changed()` is the main state-sync hook, coordinating association state, reserved-page download, default port, beamforming, beacon filter, DTIM/beacon updates, coex notifications, and LPS recalculation. Station add/remove/key handling delegate into core/security helpers and update firmware state as needed.
- Scan integration: supports both software scan callbacks and firmware scan offload (`rtw_ops_hw_scan()`, `rtw_ops_cancel_hw_scan()`), relying on `fw.c` reserved-page and scan-offload machinery.
- Configuration hooks: channel changes, RX filter programming, EDCA parameter programming, bitrate mask propagation to stations, antenna set/get, RTS threshold, SAR, PM suspend/resume, and restart completion.
- Dependencies: broad fan-out into core modules (`tx`, `fw`, `mac`, `coex`, `ps`, `bf`, `wow`, `sar`, `sec`) plus mac80211/cfg80211 APIs and per-vif/per-sta private structures.
- Risks: most ops take `rtwdev->mutex` and may trigger deep side effects like leaving power-save, downloading reserved pages, or aborting scans; ordering is important, especially around association, key removal, and scan cancellation.
- Study notes: if tracing a user-visible behavior, this is usually the top entrypoint file; the static `rtw_vif_port[]` table also documents the port-to-register mapping used when programming multiple interfaces.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mcu.c`
- Purpose: owns MT7601U MCU transport, firmware upload, and higher-level in-band commands used by PHY/init code.
- Important symbols: `mt7601u_mcu_msg_send()` serializes command submission with `dev->mcu.mutex`, assigns 4-bit sequence IDs for reply-bearing commands, wraps packets with `mt7601u_dma_skb_wrap_cmd()`, and optionally waits in `mt7601u_mcu_wait_resp()`. `mt7601u_mcu_function_select()` and `mt7601u_mcu_calibrate()` are the main generic command builders.
- Firmware path: `mt7601u_load_firmware()` validates `struct mt76_fw_header`, programs USB/FCE/PBF registers, and calls `mt7601u_upload_firmware()`, which splits ILM/DLM into `MCU_FW_URB_MAX_PAYLOAD` chunks via `mt7601u_dma_fw()` and waits for `firmware_running()` on `MT_MCU_COM_REG0`.
- Dependencies/integration: depends on USB helpers from `usb.c`, DMA wrapping from `dma.h`, register accessors from `usb.c`/`mt7601u.h`, and tracepoints from `trace.h`. PHY code uses this file for bandwidth/TSSI/calibration operations.
- Risks: response matching only checks seq/event type, so unexpected firmware responses can produce retries/timeouts; recursive chunking in `mt7601u_write_reg_pairs()` and `mt7601u_burst_write_regs()` is simple but stack-recursive; firmware validity checks are size-based only, with no stronger integrity verification.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mcu.h`
- Purpose: MCU-facing constants and public API for the MT7601U driver.
- Important symbols: register offsets like `MT_MCU_COM_REG0/1`; memory map bases `MT_MCU_MEMMAP_WLAN/BBP/RF`; command enums `enum mcu_cmd`, function selectors `enum mcu_function`, and calibration IDs `enum mcu_calibrate`.
- Dependencies/integration: consumed by `mcu.c` and `phy.c`; `INBAND_PACKET_MAX_LEN` constrains register-write batching in `mcu.c`.
- Risks/study notes: enum numeric values are ABI-like firmware contract points; changing them would silently break MCU protocol.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mt7601u.h`
- Purpose: central driver header defining device state, queue/buffer structures, work items, and cross-file APIs.
- Important symbols: `struct mt7601u_dev` aggregates hardware state, USB endpoints, MCU state, TX/RX queues, calibration state, EEPROM-derived power/temperature fields, and locking domains (`vendor_req_mutex`, `reg_atomic_mutex`, `hw_atomic_mutex`, spinlocks).
- Integration role: every MT7601U source file depends on this header; wrappers like `mt76_rr/wr/rmw/set/clear` adapt this standalone driver to mt76-style call sites.
- Configuration/state: `MT7601U_STATE_*` bits gate removed/running/scanning/stat paths; timing constants (`MT_CALIBRATE_INTERVAL`, frequency-calibration delays) drive delayed-work scheduling in `phy.c`.
- Risks: concurrency model is spread across many locks with different scopes; correct lock selection is critical for register access, USB control transfers, and mac80211 callbacks.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/phy.c`
- Purpose: RF/BBP register accessors plus channel setup, temperature/TSSI compensation, AGC tuning, and runtime calibration.
- Important symbols: low-level accessors `mt7601u_rf_wr/rr/rmw` and `mt7601u_bbp_wr/rr/rmw/rmc`; channel switching in `__mt7601u_phy_set_channel()`; periodic work handlers `mt7601u_phy_calibrate()` and `mt7601u_phy_freq_cal()`.
- Calibration flow: `mt7601u_init_cal()` runs MCU calibrations (`MCU_CAL_R`, `TXDCOC`, `LOFT`, `TXIQ`, `RXIQ`, `DPD`), RX DC calibration, TSSI DC/gain calibration, and temperature compensation. Runtime paths keep TSSI-based TX power and RF frequency offset aligned.
- Dependencies/integration: uses EEPROM tables (`eeprom.h`, `initvals_phy.h`), MCU commands from `mcu.c`, tracepoints from `trace.h`, and register definitions from `regs.h`. Work scheduling ties into mac80211 via `ieee80211_queue_delayed_work()`.
- Risks: many routines assume firmware/WLAN state bits are already correct; calibration logic uses magic thresholds and hardware timings from vendor code; several flows tolerate read failures or partial progress, which may complicate debugging power/range issues.
- Study notes: `mt7601u_bbp_r47_get()` is a key indirect sensor read helper; `mt7601u_tssi_cal()` is the main closed-loop TX power adjustment routine.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/regs.h`
- Purpose: register map and bitfield definitions for MT7601U/MT76xx hardware blocks.
- Important symbols: USB DMA/FCE/PBF/MAC/RF/BBP/EDCA/TX power registers, e.g. `MT_USB_DMA_CFG`, `MT_RF_CSR_CFG`, `MT_BBP_CSR_CFG`, `MT_TX_ALC_CFG_*`, `MT_MAC_SYS_CTRL`.
- Integration role: foundational hardware ABI for all MT7601U C files; `FIELD_PREP/FIELD_GET` use these masks for packed register access.
- Risks/study notes: this file is effectively silicon documentation encoded as macros. A malformed mask or offset breaks multiple call sites silently. There is at least one suspicious incomplete macro line: `#define MT_TXOP_CTRL` with no value, likely harmless if unused but worth noting.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/trace.c`
- Purpose: tracepoint instantiation unit for the MT7601U driver.
- Important symbols: `CREATE_TRACE_POINTS` before including `trace.h`.
- Integration role: provides the single translation unit that emits tracepoint definitions declared in `trace.h`.
- Risks/study notes: intentionally minimal; build correctness depends on only one TU defining `CREATE_TRACE_POINTS`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/trace.h`
- Purpose: ftrace/tracepoint schema for register access, USB URBs, MCU messaging, RF/BBP ops, RX/TX paths, and calibration events.
- Important symbols: reusable event classes `dev_reg_evtu`, `dev_rf_reg_evt`, `dev_bbp_reg_evt`, and concrete events such as `mt_mcu_msg_send`, `mt_submit_urb`, `mt_rx`, `mt_tx`, `freq_cal_offset`.
- Dependencies/integration: reaches into `struct mt7601u_dev`, `struct mt7601u_rxwi`, and `struct mt76_txwi`; called broadly from `usb.c`, `mcu.c`, `phy.c`, and `tx.c`.
- Risks: tracepoints dereference live packet/register structures, so callers must ensure pointers/reference lifetimes are valid at trace time; the tracing surface is rich enough to reconstruct protocol flow during driver bring-up.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/tx.c`
- Purpose: mac80211 TX entrypoint, TXWI construction, queue mapping, status cleanup, and EDCA configuration.
- Important symbols: `skb2q()` maps mac80211 AC queues into hardware queue order; `mt7601u_push_txwi()` builds per-packet firmware TX descriptors; `mt7601u_tx_pktid_enc/dec()` implement a workaround for unreliable retry reporting.
- Integration role: `mt7601u_tx()` prepares SKBs for DMA enqueue via `mt7601u_dma_enqueue_tx()`, while `mt7601u_tx_stat()` pulls completion/retry info from MAC status FIFO and hands it to generic mt76 helpers.
- Dependencies: relies on `mac.h` structures/helpers not shown (`mt76_mac_tx_rate_val`, `mt7601u_mac_fetch_tx_status`, `mt76_send_tx_status`), and on header-pad helpers in `util.c`.
- Risks: retry accounting is intentionally approximate; status-driver private storage holds original packet length as a cast pointer, so assumptions about width/lifetime matter; TX path depends on correct headroom/padding before DMA.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/usb.c`
- Purpose: USB probe/disconnect/PM entrypoints plus buffer allocation, URB submission, vendor control transfer helpers, and register read/write plumbing.
- Important symbols: `mt7601u_usb_submit_buf()`, `mt7601u_vendor_request()`, `mt7601u_rr/wr/rmw/rmc()`, `mt7601u_assign_pipes()`, `mt7601u_probe()`.
- Integration role: this is the hardware transport backbone for the whole driver. Register accesses go through vendor requests; bulk endpoints carry RX/TX/MCU traffic; probe initializes `mt7601u_dev`, validates chip revision, then calls hardware init/registration.
- Dependencies: uses endpoint enums/constants from `usb.h`, tracepoints from `trace.h`, and higher-level init helpers from unseen files.
- Risks: endpoint assignment assumes exact counts (`__MT_EP_IN_MAX`, `__MT_EP_OUT_MAX`); vendor requests retry transient errors but mark device removed on `-ENODEV`; open-coded 16-bit split writes mean register ABI is little-endian and offset-limited.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/usb.h`
- Purpose: USB constants, endpoint enums, vendor request IDs, and helper prototypes.
- Important symbols: firmware name `MT7601U_FIRMWARE`, request IDs `MT_VEND_DEV_MODE`, `MT_VEND_WRITE`, `MT_VEND_MULTI_READ`, endpoint enums `MT_EP_IN_*` and `MT_EP_OUT_*`.
- Integration role: shared contract for `usb.c` and `mcu.c`; `mt7601u_urb_has_error()` centralizes which URB statuses are treated as fatal.
- Risks/study notes: `MT7601U_FIRMWARE_PATHS` depends on `mt7601u_fw_paths` being visible in `mcu.c`; vendor request IDs are firmware/boot ROM ABI.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/util.c`
- Purpose: add/remove 2-byte header padding required when 802.11 header length is not 4-byte aligned.
- Important symbols: `mt76_remove_hdr_pad()` and `mt76_insert_hdr_pad()`.
- Integration role: used by TX status completion and TX preparation so DMA-visible packet layout matches hardware expectations while mac80211-visible SKBs stay normal.
- Risks: direct `memmove()` over skb data assumes enough writable headroom after `skb_cow()`; small but ABI-relevant packet-format helper.

## `sources/bpf-next/drivers/net/wireless/microchip/Kconfig`
- Purpose: top-level vendor menu gate for Microchip wireless drivers.
- Important symbols/configuration: `config WLAN_VENDOR_MICROCHIP`, default `y`, and subordinate include of `wilc1000/Kconfig`.
- Integration role: purely build-time visibility control in Kconfig hierarchy.
- Risks/study notes: saying `N` only hides prompts, per the help text; it does not alter code outside Kconfig selection.

## `sources/bpf-next/drivers/net/wireless/microchip/Makefile`
- Purpose: build-system entry for Microchip wireless subtree.
- Important symbols/configuration: `obj-$(CONFIG_WILC1000) += wilc1000/`.
- Integration role: compiles the `wilc1000` subdirectory only when `CONFIG_WILC1000` is selected.
- Risks/study notes: none beyond standard kbuild wiring.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/Kconfig`
- Purpose: configuration options for the WILC1000/WILC3000 driver family and transport-specific frontends.
- Important symbols/configuration: core `WILC1000`, transport options `WILC1000_SDIO` and `WILC1000_SPI`, plus `WILC1000_HW_OOB_INTR` for SDIO out-of-band interrupts.
- Dependencies: SDIO requires `CFG80211 && INET && MMC`; SPI requires `CFG80211 && INET && SPI` and selects `CRC7`/`CRC_ITU_T`.
- Integration role: determines which transport objects from the Makefile are linked.
- Risks/study notes: help text still uses Atmel branding although code/module names are Microchip.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/Makefile`
- Purpose: kbuild object composition for WILC core and transport modules.
- Important symbols/configuration: `wilc1000-objs := cfg80211.o netdev.o mon.o hif.o wlan_cfg.o wlan.o`, with transport-specific composite modules `wilc1000-sdio.o` and `wilc1000-spi.o`.
- Integration role: shows the architectural split: cfg80211/netdev/HIF/monitor core plus bus-specific shims.
- Risks/study notes: object grouping makes `cfg80211.o` and `netdev.o` part of the always-built common core once `CONFIG_WILC1000` is enabled.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/cfg80211.c`
- Purpose: cfg80211-facing policy layer for WILC devices: scan/connect/disconnect, key management, P2P remain-on-channel/mgmt TX, AP/station operations, power, and wiphy creation.
- Important symbols: callback bridges `cfg_scan_result()` and `cfg_connect_result()`, `wilc_cfg80211_ops`, `wilc_create_wiphy()`, and helper parsers for P2P channel attributes and management frames.
- Dependencies/integration: translates cfg80211 operations into HIF commands in `hif.c`; relies heavily on `struct wilc_vif`, `struct wilc_priv`, and firmware-facing helpers like `wilc_scan()`, `wilc_set_join_req()`, `wilc_add_ptk()`, `wilc_add_beacon()`.
- Risks: key retrieval paths assume key slots are populated and do not null-check before dereference; scan-aborted handling reports `.aborted = false` in both DONE and ABORTED paths; P2P/public-action parsing mutates vendor IEs in-place before forwarding.
- Study notes: this file is the best map of external Linux wireless semantics to internal firmware protocol expectations.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/cfg80211.h`
- Purpose: public interface for cfg80211-layer initialization and monitor helpers.
- Important symbols: `wilc_cfg80211_init()`, `wilc_cfg80211_register()`, monitor interface helpers, host-interface init/deinit hooks, and `wilc_get_wl_to_vif()`.
- Integration role: included by monitor/HIF/netdev code to access cfg80211-owned helpers.
- Risks/study notes: thin header; ownership split is that cfg80211.c creates `wiphy`, while netdev/HIF use the exported lifecycle helpers.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/fw.h`
- Purpose: firmware-facing packed structures and limits for WILC configuration payloads.
- Important symbols: PMKID structures, key payload formats (`wilc_sta_wpa_ptk`, `wilc_ap_wpa_ptk`, `wilc_wpa_igtk`, `wilc_gtk_key`), `struct wilc_join_bss_param`, and `struct wilc_external_auth_param`.
- Integration role: HIF code serializes these packed layouts into WID messages sent to firmware.
- Risks: structure packing and flexible-array layout are ABI-critical; any field reordering or alignment change breaks firmware communication. `get_bank_offset_from_bank_index()` encodes NVMEM bank register mapping logic.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/hif.c`
- Purpose: host interface engine that serializes cfg80211/netdev requests into WID config packets, manages asynchronous firmware events, timers, and per-VIF connection/scan/remain-on-channel state.
- Important symbols: `struct host_if_msg` work items, `wilc_scan()`, `wilc_set_join_req()`, `wilc_disconnect()`, `wilc_parse_join_bss_param()`, timer callbacks, and event receivers `wilc_network_info_received()`, `wilc_gnrl_async_info_received()`, `wilc_scan_complete_received()`.
- Integration role: central bridge between upper layers (`cfg80211.c`, `netdev.c`) and lower firmware transport (`wilc_send_config_pkt`, `wlan_cfg`/`wlan` code not shown). Uses ordered workqueue to avoid doing policy/state transitions in interrupt or timer context.
- Risks: many ownership transitions on `req_ies`, `resp_ies`, `join_params`, and async work messages; several state machines depend on precise `hif_state` transitions; firmware event routing uses VIF IDs encoded in frame tails, so malformed input could misroute work.
- Study notes: WID lists are the real firmware command vocabulary; `wilc_parse_join_bss_param()` is the key serializer from cfg80211 BSS representation to firmware join payload.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/hif.h`
- Purpose: public HIF state/operation definitions.
- Important symbols: interface mode enums (`WILC_AP_MODE`, `WILC_STATION_MODE`, etc.), `enum host_if_state`, `struct host_if_drv`, `struct wilc_conn_info`, `struct wilc_remain_ch`, and exported HIF APIs.
- Integration role: shared by cfg80211/netdev/HIF core; defines timer-owned state and scan/connect callback contracts.
- Risks/study notes: `HOST_IF_EXTERNAL_AUTH` adds WPA3/SAE handshake staging; `host_if_drv` is the mutable per-interface firmware-control state object used nearly everywhere.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/mon.c`
- Purpose: monitor-mode shim that wraps management/data frames with radiotap headers and supports monitor-originated management TX.
- Important symbols: `wilc_wfi_monitor_rx()`, `wilc_wfi_mon_xmit()`, `wilc_wfi_init_mon_interface()`, `wilc_wfi_deinit_mon_interface()`.
- Integration role: used when cfg80211 creates a monitor interface on top of an AP/GO VIF. Management TX goes through `wilc_wlan_txq_add_mgmt_pkt()`, while non-management frames use normal `wilc_mac_xmit()`.
- Risks: management/data classification uses address comparisons and a special deauth+broadcast shortcut; malformed radiotap lengths or unexpected frame layouts can misclassify packets.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/netdev.c`
- Purpose: Linux net_device lifecycle, firmware loading/startup, IRQ/thread setup, TX queue management, RX delivery, and multi-interface bookkeeping.
- Important symbols: `wilc_mac_open()/wilc_mac_close()`, `wilc_wlan_initialize()/deinitialize()`, `wilc_mac_xmit()`, `wilc_frmw_to_host()`, `wilc_wfi_mgmt_rx()`, `wilc_netdev_ifc_init()`.
- Firmware/init path: selects firmware filename by chip ID, downloads it, waits for firmware sync, then applies a large default WID configuration in `wilc_init_fw_config()`.
- Dependencies/integration: ties cfg80211/HIF core to transport-independent WLAN core (`wilc_wlan_*` helpers not shown). Uses SRCU-protected `vif_list` for concurrent RX/TX and interface management.
- Risks: initialization/error-unwind path is long and stateful; MAC address uniqueness enforcement reads chip MACs from all VIFs; queue flow control is global across VIFs and may stop/wake all netdev queues together.

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/netdev.h`
- Purpose: central shared types for WILC netdev/cfg80211/HIF layers.
- Important symbols: `struct wilc`, `struct wilc_vif`, `struct wilc_priv`, per-driver locks/completions/queues, static 2.4 GHz channel/rate tables, multicast/PMKID constants, and `wilc_for_each_vif` SRCU iterator.
- Integration role: analogous to `mt7601u.h` for the WILC stack; almost every WILC source includes it directly or indirectly.
- Risks: driver-wide state is dense and concurrency-heavy; `wilc_for_each_vif` requires caller SRCU discipline; interface/channel/rate tables here directly determine wiphy capabilities exposed in `cfg80211.c`.
- Study notes: `struct wilc` is the top-level object to understand lifecycle; `struct wilc_vif` holds per-interface state including HIF, cfg80211, monitor, auth, and BSS tracking.

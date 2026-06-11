## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/regs.h`
- Purpose: central register/bitfield catalog for `mt7996`, including per-band base indirection and revision-dependent offsets. `struct mt7996_reg_desc`, `struct __base`, `struct __map`, `enum base_rev`, and `enum offs_rev` define how runtime code translates logical blocks to actual MMIO addresses.
- Important symbols/integration: `__BASE()` and `__OFFS()` are the core abstraction points; almost every block macro (`MT_WF_TMAC`, `MT_WF_DMA`, `MT_WF_MIB`, `MT_WFDMA0`, interrupt masks, remap registers, LED/debug/PHYRX/WED-related areas) depends on `dev->reg`. Risks/study notes: many counters are marked clear-on-read, some offsets are revision-specific, and several interrupt bits/macros differ across chips (`mt7990`/`mt7992` comments), so callers must pair the right SoC mode with the right masks.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/npu.c`
- Purpose: integrates `mt76` with Airoha NPU/PPE offload for RX/TX queues, TC flower offload, IRQ/NAPI handling, and NPU lifecycle. It manages NPU-specific DMA descriptors and wires NPU RX packets back into the normal `drv->rx_skb` path.
- Important symbols/integration: `mt76_npu_fill_rx_queue`, `mt76_npu_dequeue`, `mt76_npu_rx_poll`, `mt76_npu_rx_queue_init`, `mt76_npu_init/deinit`, and `mt76_npu_net_setup_tc` are the main entry points; dependencies include `airoha_npu_*`, `airoha_ppe_*`, `page_pool`, `NAPI`, RCU, and driver callbacks in `dev->drv`. Risks/study notes: RX dequeue assumes descriptor ownership bits are coherent, multi-frame assembly is partial, `mt76_npu_dma_add_buf` explicitly ignores unlinear SKBs, and the code is concurrency-heavy with mutex/RCU/IRQ/NAPI interactions.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/pci.c`
- Purpose: tiny PCI helper layer for ASPM management.
- Important symbols/integration: `mt76_pci_disable_aspm()` reads link control on device and parent, tries `pci_disable_link_state()`, then falls back to manually clearing `PCI_EXP_LNKCTL_ASPMC`; `mt76_pci_aspm_supported()` is really a “currently enabled” check rather than capability discovery. Risks/study notes: return semantics are narrow, and both functions depend on parent bridge state matching device state.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/scan.c`
- Purpose: generic mt76 hardware-scan orchestration, including offchannel transitions, probe request injection, beacon waiting on passive/radar channels, and scan completion cleanup.
- Important symbols/integration: `mt76_hw_scan`, `mt76_scan_work`, `mt76_scan_send_probe`, `mt76_scan_rx_beacon`, and `mt76_abort_scan`; it depends on mac80211 scan requests, `mt76_set_channel`, `mt76_offchannel_notify`, and vif/phy link helpers. Risks/study notes: scan state is split across `dev->scan`, `scan_lock`, delayed work, and phy flags; completion suppresses `ieee80211_scan_completed()` during MCU reset, and passive-channel probing is gated by a beacon-first path.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio.c`
- Purpose: common SDIO bus helpers for `mt76`, covering register access, mailbox-based pre-MCU access, SDIO HW init, queue allocation, worker setup, and queue cleanup.
- Important symbols/integration: `mt76s_rr/wr/rmw`, `mt76s_hw_init`, `mt76s_alloc_rx_queue`, `mt76s_alloc_tx`, `mt76s_init`, `mt76s_deinit`; it depends on `sdio_func`, mailbox registers from `sdio.h`, `readx_poll_timeout`, and generic `mt76_worker`/queue APIs. Risks/study notes: mailbox accesses are synchronous and host-claimed, `mt76s_wr_rp/rd_rp` ignore the `base` argument and use `data->reg` directly, and TX/RX progress relies on cooperating worker threads rather than NAPI/URB completion.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio.h`
- Purpose: SDIO register/bitfield definitions and the parsed interrupt layout used by the SDIO transport.
- Important symbols/integration: `MCR_*`, `WHLPCR_*`, `WHIER_*`, queue count masks, mailbox registers, `enum mt76_connac_sdio_ver`, and `struct mt76s_intr`; `sdio.c` and `sdio_txrx.c` consume these heavily. Risks/study notes: comments distinguish CONNAC vs CONNAC2-only fields, so transport code must branch correctly on `hw_ver`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio_txrx.c`
- Purpose: SDIO data-plane engine for RX/TX batching, quota accounting, interrupt parsing, and deferred worker-driven IO.
- Important symbols/integration: `mt76s_rx_handler`, `mt76s_rx_run_queue`, `mt76s_tx_run_queue`, `mt76s_txrx_worker`, `mt76s_sdio_irq`, `mt76s_txqs_empty`; it depends on parsed `mt76s_intr`, `sdio_readsb/writesb`, scheduling quotas in `dev->sdio.sched`, and generic `drv->rx_skb` / `tx_status_data` hooks. Risks/study notes: quota logic is central to forward progress, RX length parsing trusts device-provided descriptors, and interrupt masking/unmasking is manual around the worker loop, so missed wakeups or quota starvation would be hard failure modes.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/testmode.c`
- Purpose: generic NL80211 testmode implementation for mt76, including parameter parsing, state transitions, synthetic TX frame generation, and stats dumping.
- Important symbols/integration: `mt76_tm_policy`, `mt76_testmode_alloc_skb`, `mt76_testmode_tx_init/start/stop`, `mt76_testmode_set_state`, `mt76_testmode_cmd`, and `mt76_testmode_dump`; it depends on per-driver `test_ops`, mac80211 tx metadata, and normal TX worker scheduling. Risks/study notes: only legacy/HT/VHT TX rate setup is interpreted locally, HE mode selection is mostly deferred to driver-specific handling; large test frames are emitted via frag lists, and state changes must unwind `TX_FRAMES` cleanly to avoid leaked pending work.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/testmode.h`
- Purpose: ABI definition for mt76 testmode netlink attributes, stats attributes, RX metadata attributes, and abstract test states/tx modes.
- Important symbols/integration: `enum mt76_testmode_attr`, `enum mt76_testmode_stats_attr`, `enum mt76_testmode_rx_attr`, `enum mt76_testmode_state`, `enum mt76_testmode_tx_mode`, plus exported `mt76_tm_policy`. Risks/study notes: this is effectively userspace-facing API surface; attribute numbering and meaning are stability-sensitive.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/trace.c`
- Purpose: tracepoint definition unit for generic mt76 trace events.
- Important symbols/integration: defines `CREATE_TRACE_POINTS`, includes `trace.h`, and exports `mac_txdone` and `dev_irq` tracepoints. Risks/study notes: minimal implementation; real ABI lives in `trace.h`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/trace.h`
- Purpose: generic mt76 tracepoint schema for register reads/writes, IRQ status, and TX completion identifiers.
- Important symbols/integration: `dev_reg_evt` class, `reg_rr`, `reg_wr`, `dev_irq`, `dev_txid_evt`, `mac_txdone`; depends on `struct mt76_dev` and kernel tracepoint infrastructure. Risks/study notes: formatting assumes `dev->hw->wiphy` is valid; tracepoints are lightweight observability hooks across bus/IRQ/TX paths.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/tx.c`
- Purpose: core mt76 TX scheduling and completion logic shared across transports, including pending queues, mac80211 TXQ integration, packet-id tracking, power-save release, token accounting, and testmode completion handling.
- Important symbols/integration: `mt76_tx`, `mt76_txq_schedule*`, `mt76_tx_status_skb_add/get/done`, `__mt76_tx_complete_skb`, `mt76_queue_tx_complete`, `mt76_token_consume/release`, `mt76_rx_token_consume/release`; it depends on `queue_ops`, driver callbacks, mac80211 TXQ APIs, WED, and RCU-protected WCID state. Risks/study notes: logic spans multiple locks (`status_lock`, queue locks, `token_lock`, `phy->tx_lock`), packet-id timeouts are used to recover missing TXS, and offchannel/pending scheduling has subtle list requeue conditions.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb.c`
- Purpose: common USB transport for mt76, covering vendor control transfers, register access, scatter-gather RX/TX URBs, worker-driven RX/TX status handling, and queue allocation/teardown.
- Important symbols/integration: `__mt76u_vendor_request`, `mt76u_rr/wr/rmw`, `mt76u_alloc_queues`, `mt76u_stop_rx`, `mt76u_stop_tx`, `mt76u_init`; depends on USB core, page pools, `usb_trace`, driver callbacks, and queue ops. Risks/study notes: control accesses serialize on `usb_ctrl_mtx`, RX path has SG and non-SG modes, and stop paths contain recovery logic for device removal or stuck URBs.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb_trace.c`
- Purpose: tracepoint definition unit for USB-specific mt76 tracing.
- Important symbols/integration: just instantiates `usb_trace.h` tracepoints with `CREATE_TRACE_POINTS`.
- Risks/study notes: no runtime logic; all semantics live in the header.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb_trace.h`
- Purpose: USB-specific tracepoint schema for control-register accesses and URB submission/completion visibility.
- Important symbols/integration: `usb_reg_rr`, `usb_reg_wr`, `submit_urb`, and `rx_urb`; depends on `struct urb` and `struct mt76_dev`. Risks/study notes: useful for diagnosing transport-level stalls and short transfers.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/util.c`
- Purpose: small shared helpers for polling, WCID bitmap allocation, RSSI aggregation, and the generic worker-thread main loop.
- Important symbols/integration: `__mt76_poll`, `____mt76_poll_msec`, `mt76_wcid_alloc`, `mt76_get_min_avg_rssi`, `__mt76_worker_fn`; these support bus code, station accounting, and the worker API in `util.h`. Risks/study notes: polling helpers are busy/sleep loops around `__mt76_rr`, and `mt76_get_min_avg_rssi` mutates `inactive_count` while reading RSSI, so it is both a query and aging operation.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/util.h`
- Purpose: shared inline helpers and worker abstraction definition.
- Important symbols/integration: `struct mt76_worker`, state bits `MT76_WORKER_SCHEDULED/RUNNING`, WCID mask helpers, `mt76_skb_set_moredata`, and inline worker lifecycle helpers (`setup/schedule/disable/enable/teardown`). Risks/study notes: worker scheduling intentionally coalesces repeated wakeups; parked workers have state zeroed, which matters for callers assuming edge-triggered scheduling.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/wed.c`
- Purpose: integration layer between mt76 and MediaTek WED offload for RX buffer population, ring setup/reset, token budgeting, and TC setup.
- Important symbols/integration: `mt76_wed_init_rx_buf`, `mt76_wed_release_rx_buf`, `mt76_wed_dma_setup`, `mt76_wed_offload_enable/disable`, `mt76_wed_net_setup_tc`, `mt76_wed_dma_reset`; depends on `mtk_wed_device_*`, RX token helpers, DMA queue reset/fill helpers, and completion objects in `dev->mmio`. Risks/study notes: queue flags are temporarily rewritten during setup, several ring types have custom reset/fill behavior, and WED token resizing directly affects TX blocking thresholds.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/Kconfig`
- Purpose: build-time config entry for the standalone `mt7601u` USB driver.
- Important symbols/integration: `CONFIG_MT7601U` is a tristate gated by `MAC80211` and `USB`.
- Risks/study notes: no hidden selects here; dependency footprint is intentionally small.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/Makefile`
- Purpose: object list and per-file CFLAGS for `mt7601u`.
- Important symbols/integration: aggregates `usb.o init.o main.o mcu.o trace.o dma.o core.o eeprom.o phy.o mac.o util.o debugfs.o tx.o`; `CFLAGS_trace.o := -I$(src)` suggests local trace header generation needs explicit include path. Risks/study notes: object ordering is conventional; trace build is the notable special case.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/core.c`
- Purpose: basic readiness/polling helpers specific to the older `mt7601u` driver.
- Important symbols/integration: `mt7601u_wait_asic_ready`, `mt76_poll`, and `mt76_poll_msec`; they wrap register polling with device-removal awareness and logging. Risks/study notes: unlike generic mt76 helpers, these emit device-specific timeout errors and depend on `MT7601U_STATE_REMOVED`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/debugfs.c`
- Purpose: debugfs surface for live register access and internal statistics/eeprom dumps.
- Important symbols/integration: `fops_regval`, `mt7601u_ampdu_stat_show`, `mt7601u_eeprom_param_show`, and `mt7601u_init_debugfs`; depends on `dev->stats`, EEPROM structures, and generic register helpers. Risks/study notes: raw register write access is powerful and unsafe by design; stats formatting reveals expected internal counter layout.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/dma.c`
- Purpose: USB DMA/URB engine for `mt7601u`, including RX aggregation parsing, page-backed RX reuse, TX queueing by USB endpoint, and tasklet-based completion handling.
- Important symbols/integration: `mt7601u_rx_skb_from_seg`, `mt7601u_rx_process_entry`, `mt7601u_complete_rx`, `mt7601u_rx_tasklet`, `mt7601u_dma_submit_tx`, `mt7601u_dma_enqueue_tx`, `mt7601u_dma_init/cleanup`; depends on `dma.h`, `mac.c` RX parsing, USB bulk URBs, and tasklets. Risks/study notes: RX parsing trusts DMA/FCE layout heavily, tasklets coordinate with queue indices under spinlocks, and endpoint mapping is hardcoded with TODOs for management traffic.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/dma.h`
- Purpose: `mt7601u` DMA descriptor definitions and helpers for wrapping SKBs into device TX DMA format.
- Important symbols/integration: TX/RX descriptor masks, `enum mt76_msg_port`, `enum mt76_info_type`, `enum mt76_qsel`, `enum mt76_evt_type`, and inline helpers `mt7601u_dma_skb_wrap()` / `mt7601u_dma_skb_wrap_pkt()`. Risks/study notes: the inline wrappers encode transport ABI directly; padding and trailing zero requirements are part of the on-wire format.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/eeprom.c`
- Purpose: reads and interprets MT7601U efuse/EEPROM contents into runtime calibration and regulatory state.
- Important symbols/integration: `mt7601u_efuse_read`, `mt7601u_efuse_physical_size_check`, `mt7601u_set_chip_cap`, `mt7601u_set_channel_power`, `mt7601u_config_tx_power_per_rate`, and `mt7601u_eeprom_init`; depends on efuse control registers, `eeprom.h` layouts, MAC register writers, and channel/power tables. Risks/study notes: invalid fields are common and normalized defensively, unsupported HW RF control is logged but not handled, and EEPROM contents directly program TX power tables.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/eeprom.h`
- Purpose: EEPROM field map, capability bit definitions, and parsed EEPROM data structures for MT7601U.
- Important symbols/integration: `enum mt76_eeprom_field`, NIC config masks, `struct mt7601u_eeprom_params`, per-rate power structs, and signed-6-bit conversion helpers `s6_validate/s6_to_int/int_to_s6`. Risks/study notes: this is the authoritative layout contract between raw efuse bytes and driver calibration logic.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/init.c`
- Purpose: MT7601U hardware bring-up/teardown and mac80211 device registration scaffolding.
- Important symbols/integration: `mt7601u_chip_onoff`, `mt7601u_init_hardware`, `mt7601u_mac_start/stop`, `mt7601u_alloc_device`, `mt7601u_register_device`; it sequences MCU init, DMA init, MAC/BBP/RF defaults, EEPROM/PHY init, workqueues, channel/rate tables, and mac80211 capabilities. Risks/study notes: init has many hard dependencies and explicit rollback labels; several comments note vendor-driver quirks, and beacon/WCID memory initialization is done via bulk register writes.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/initvals.h`
- Purpose: static initialization register tables for MT7601U MAC and BBP blocks.
- Important symbols/integration: `bbp_common_vals`, `bbp_chip_vals`, `mac_common_vals`, `mac_chip_vals`; these are consumed by `mt7601u_write_reg_pairs()` during bring-up. Risks/study notes: values are opaque hardware tuning data; the file is effectively firmware-adjacent configuration rather than logic.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/initvals_phy.h`
- Purpose: static RF/BBP initialization and temperature/bandwidth mode tables for MT7601U PHY.
- Important symbols/integration: `RF_REG_PAIR`, `rf_central`, `rf_channel`, `rf_vga`, and the `bbp_mode_table` over normal/high/low temperature and 20/40 MHz variants. Risks/study notes: this is calibration-heavy hardware data; comments indicate some values intentionally override channel-specific behavior, especially around CCK channel 14.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mac.c`
- Purpose: MT7601U MAC-layer helpers for address programming, RX parsing, TX status decoding/reporting, protection/preamble/TSF configuration, WCID/key programming, and periodic MAC stats work.
- Important symbols/integration: `mt7601u_set_macaddr`, `mt76_mac_process_rx`, `mt7601u_mac_fetch_tx_status`, `mt76_send_tx_status`, `mt7601u_mac_set_protection`, `mt7601u_mac_work`, `mt7601u_mac_wcid_setup`, `mt76_mac_wcid_set_key`, `mt76_mac_shared_key_setup`; depends on `mac.h`, EEPROM-derived settings, trace hooks, and mac80211 rate/status structs. Risks/study notes: RX parsing infers hardware semantics from undocumented fields, beacon RSSI/freq tracking piggybacks on receive path, and key/WCID programming is register-level state that must stay consistent with `main.c` station lifecycle.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mac.h`
- Purpose: MT7601U MAC ABI structs and bitfields for RXWI/TXWI and TX status decoding.
- Important symbols/integration: `struct mt76_tx_status`, `struct mt7601u_rxwi`, `struct mt76_txwi`, RXINFO/RXWI/TXWI masks, PHY mode enums, and exported helper prototypes. Risks/study notes: layout/packing are hardware ABI critical; parser code in `dma.c` and `mac.c` depends on these exact definitions.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/main.c`
- Purpose: mac80211 ops implementation for MT7601U, covering start/stop, interface and station lifecycle, channel config, RX filter config, BSS changes, scan hooks, key setup, AMPDU actions, and rate-table updates.
- Important symbols/integration: `mt7601u_ops`, `mt7601u_start/stop`, `mt7601u_add_interface`, `mt7601u_config`, `mt76_configure_filter`, `mt7601u_bss_info_changed`, `mt7601u_sta_add/remove`, `mt7601u_set_key`, `mt76_ampdu_action`; it connects mac80211 events to lower-level helpers in `init.c`, `mac.c`, `phy.c`, and DMA/TX code. Risks/study notes: only station mode is exposed, WCID allocation is local and capped, scan handling is software-scan only, and several behaviors depend on side effects in shared state like `dev->rxfilter`, `wcid_mask`, and calibration work scheduling.

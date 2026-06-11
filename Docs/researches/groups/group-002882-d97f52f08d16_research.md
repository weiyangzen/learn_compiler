## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/main.c`
- Purpose: core `rtw88` driver orchestration for mac80211-facing device lifecycle, station/vif bookkeeping, firmware loading/dump/recovery, watchdog-driven maintenance, channel state updates, and hardware registration.
- Important globals/config: module params `rtw_disable_lps_deep_mode`, `rtw_bf_support`, `rtw_debug_mask`, and global `rtw_edcca_enabled`; static 2.4/5 GHz channel tables, rate table, and an 8822C-only iface combination limiting STA+AP to one channel.
- Key symbols:
  - `rtw_watch_dog_work()` is the periodic control loop: reschedules itself, updates throughput EWMA, toggles busy-traffic flag/coexistence notifications, runs PHY/coex dynamic mechanisms, checks beacon loss, and decides whether to enter LPS.
  - `rtw_sta_add()/rtw_sta_remove()` assign/release `mac_id`, init per-sta TXQs and RA work, and inform firmware about media status.
  - Firmware crash handling is centered on `rtw_fwcd_prep()/rtw_fwcd_next()/rtw_fwcd_dump()` plus `__fw_recovery_work()`, which collects crash logs, emits a devcoredump, tears down keys/STAs/VIFs, enters IPS, and restarts hardware.
  - Channel/radio state flows through `rtw_get_channel_params()`, `rtw_update_channel()`, `rtw_set_channel()`, and `rtw_chip_prepare_tx()`.
  - Rate adaptation state is recomputed in `rtw_update_sta_info()`, which derives RA mask, STBC/LDPC/SGI/VHT flags, and `rate_id` from station capabilities, efuse NSS, current band, RSSI gating, and optional cfg80211 bitrate masks.
  - Init/start/stop path is split across `rtw_core_init()`, `rtw_power_on()`, `rtw_core_start()`, `rtw_core_stop()`, `rtw_core_deinit()`, `rtw_register_hw()`, and `rtw_unregister_hw()`.
- Dependencies/integration: heavily depends on `fw`, `mac`, `phy`, `ps`, `coex`, `sec`, `tx`, `regd`, `efuse`, `sar`, `sdio`, `led`; publishes many helpers via `EXPORT_SYMBOL` for bus/chip-specific code.
- Risks:
  - `rtw_core_stop()` intentionally unlocks and re-locks `rtwdev->mutex` around work cancellation; callers must already hold the mutex and preserve lock ordering assumptions.
  - Watchdog/LPS decisions depend on shared counters reset every period; timing-sensitive regressions can affect power save entry or coexistence behavior.
  - Firmware recovery clears runtime state aggressively; any future per-vif or per-sta allocations not included in reset iterators risk leaks or stale hardware programming.
  - Channel-to-SAR mapping has a fallback warning path; unexpected center channels degrade to `RTW_SAR_BAND_0`.
- Study notes: this file is the control-plane hub. For behavior tracing, follow `rtw_core_init` -> firmware load -> `rtw_chip_info_setup` -> `rtw_core_start` -> watchdog -> `rtw_update_sta_info` / `rtw_set_channel` / recovery paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/main.h`
- Purpose: primary public header for the driver core, defining almost all shared enums, bitfields, capability tables, runtime structs, and exported core APIs.
- Important configuration/modeling:
  - Core capacity constants such as `RTW_MAX_MAC_ID_NUM`, `RTW_MAX_SEC_CAM_NUM`, `RTW_SCAN_MAX_SSIDS`, queue counts, channel widths, SAR band count, and watchdog cadence.
  - Central enums for HCI type, band/bandwidth, RF path/type, queue IDs, firmware type, regulatory domain, driver flags, power modes, wake flags, port IDs, and rate sections.
- Key data structures:
  - `struct rtw_dev` is the top-level device object holding bus ops, chip definition, firmware state, efuse, security CAM, PHY/DM state, coexistence, work items, completions, and embedded bus-private storage `priv[]`.
  - `struct rtw_chip_info` and `struct rtw_chip_ops` define the chip abstraction boundary: firmware names, table pointers, FIFO sizes, capability flags, and all chip-specific callbacks.
  - `struct rtw_hal`, `struct rtw_dm_info`, `struct rtw_efuse`, `struct rtw_coex`, `struct rtw_sta_info`, and `struct rtw_vif` carry most mutable runtime state used by the rest of the driver.
  - Power, SAR, firmware-coredump, tx-power, and RF-table representations are all formalized here for cross-file sharing.
- Dependencies/integration: includes mac80211, firmware, workqueue, bitfield, average, and local `util.h`/`hci.h`; almost every `.c` file in this subset depends on these declarations.
- Risks:
  - Many structs are large and stateful; modifications can silently affect memory layout assumptions of `ieee80211_alloc_hw()` private area sizing or `drv_priv` casts.
  - Several bitfield-packed structs (`rtw_phy_cond`, tx power diffs) are endianness-sensitive and assume exact field ordering.
  - Inline helpers like `rtw_acquire_macid()` are non-atomic and rely on higher-level locking discipline.
- Study notes: treat this as the driver’s schema. Understanding `rtw_dev`, `rtw_chip_info`, `rtw_hal`, and `rtw_dm_info` is prerequisite for reading `main.c`, `pci.c`, `phy.c`, and `ps.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/pci.c`
- Purpose: PCIe HCI backend implementing register access, DMA ring allocation, TX/RX descriptor handling, interrupt/NAPI flow, PCIe link power controls, and probe/remove/shutdown wiring.
- Important config: module params `disable_msi` and `disable_aspm`; DMI quirk table can also force ASPM or deep LPS off on specific platforms.
- Key symbols:
  - MMIO ops `rtw_pci_read8/16/32()` and `rtw_pci_write8/16/32()` back the generic HCI abstraction.
  - Ring lifecycle is handled by `rtw_pci_init_trx_ring()`, `rtw_pci_reset_buf_desc()`, `rtw_pci_free_trx_ring()`, and helpers for TX/RX ring SKB and DMA teardown.
  - TX path is `rtw_pci_tx_write_data()` plus queue-specific wrappers for reserved pages and H2C; descriptors are prepared, DMA-mapped, queued, and later completed in `rtw_pci_tx_isr()`.
  - RX path uses a persistent DMA buffer ring, with work pulled in `rtw_pci_rx_napi()` after `rtw_pci_rx_isr()` schedules NAPI.
  - Interrupt flow is split between top-half `rtw_pci_interrupt_handler()` that masks interrupts and threaded handler `rtw_pci_interrupt_threadfn()` that recognizes HISR bits, runs TX completions, schedules RX, and re-enables interrupts.
  - Power/link management includes `rtw_pci_deep_ps()`, `rtw_pci_link_ps()`, `rtw_pci_clkreq_set()`, and `rtw_pci_aspm_set()`, tying firmware power-save state to PCIe ASPM/CLKREQ behavior.
  - Probe path `rtw_pci_probe()` allocates `ieee80211_hw`, initializes core state, claims PCI, maps MMIO, sets up NAPI, parses chip/efuse info, registers hw, and requests IRQ.
- Dependencies/integration: plugs into `struct rtw_hci_ops`; depends on core TX/RX/FW/PS/MAC helpers from other files and on PCI kernel APIs, NAPI, DMA mapping, and mac80211 queue control.
- Risks:
  - RX descriptors store DMA addresses in `skb->cb`; any future reuse of `cb` before remap would corrupt teardown/remap logic.
  - Descriptor ownership and ring indices are timing-sensitive; bugs in `wp/rp` updates can stall queues or double-free DMA-mapped SKBs.
  - Interrupt masking/unmasking and NAPI completion are coupled; incorrect `exclude_rx` handling could lose MSI edges or leave RX polling stuck.
  - ASPM/CLKREQ control touches DBI/MDIO registers directly and is guarded by host capability plus quirks; platform-specific regressions are plausible.
- Study notes: the clean entry points are `rtw_pci_probe()`, `rtw_pci_start()/stop()`, `rtw_pci_tx_write()`, and `rtw_pci_rx_napi()`. Those show how the generic core is bound to PCIe transport.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/pci.h`
- Purpose: PCI transport header containing ring/descriptor layouts, register definitions, interrupt bits, and PCI-private state.
- Important symbols/config:
  - Descriptor/ring sizing constants: `RTK_DEFAULT_TX_DESC_NUM`, `RTK_BEQ_TX_DESC_NUM`, `RTK_MAX_RX_DESC_NUM`, `RTK_PCI_RX_BUF_SIZE`.
  - MMIO register map for DBI/MDIO, descriptor base/index/count registers, interrupt mask/status registers, and PCIe link config bits.
  - `struct rtw_pci_tx_buffer_desc` and `struct rtw_pci_rx_buffer_desc` describe hardware DMA descriptors; `struct rtw_pci_ring`, `rtw_pci_tx_ring`, and `rtw_pci_rx_ring` wrap ring state.
  - `struct rtw_pci` is the PCI-private per-device context: locks, irq masks, NAPI state, TX/RX rings, link usage accounting, and mapped BAR pointer.
- Inline helpers:
  - `avail_desc()` implements the one-slot-empty ring-space rule.
  - `max_num_of_tx_queue()` gives per-queue ring lengths.
  - `rtw_pci_get_tx_data()` overlays driver completion metadata into mac80211 TX status private storage.
  - `get_tx_buffer_desc()` computes descriptor pointer from ring write index.
- Dependencies/integration: includes `main.h`; consumed entirely by `pci.c` and chip-specific PCI drivers that call exported probe/remove helpers.
- Risks:
  - Register definitions are ABI-critical: wrong offsets or bit masks corrupt DMA, IRQ, or link-management programming.
  - `avail_desc()` semantics rely on reserved empty slot; callers must not treat `len` as full usable capacity.
  - `rtw_pci_get_tx_data()` depends on `BUILD_BUG_ON`-verified size staying within mac80211’s `status_driver_data`.
- Study notes: use this header as the transport contract when reading `pci.c`; the most important pieces are ring structs, interrupt bits, and queue-to-register mappings.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/phy.c`
- Purpose: PHY/DM implementation covering DIG, false-alarm/RSSI statistics, EDCCA/adaptivity, CFO tracking, TX power table parsing and computation, RF read/write paths, table loaders, and path diversity.
- Important symbols/config:
  - Exported rate arrays `rtw_rate_section[]` and `rtw_rate_size[]` define canonical grouping of CCK/OFDM/HT/VHT rates and are reused in power/RA logic.
  - `db_invert_table` plus conversion helpers provide approximate dB<->linear RSSI math used by `rtw_phy_rf_power_2_rssi()`.
- Key control flow:
  - `rtw_phy_init()` seeds DIG history, CCK packet-detect state, adaptivity, CFO tracking, and TX path diversity defaults.
  - `rtw_phy_dynamic_mechanism()` is the runtime PHY maintenance pipeline: statistics -> DIG -> CCK PD -> RA tracking -> path diversity -> CFO/DPK/power tracking -> adaptivity.
  - DIG logic (`rtw_phy_dig*`) uses false alarms, min RSSI, history damping, and link state to bound and update IGI.
  - Table parsing uses `rtw_parse_tbl_phy_cond()` to interpret conditional register tables keyed by cut/pkg/interface/RFE, with `check_positive()` matching against `hal->phy_cond`.
  - TX power handling is substantial: parse per-rate offsets (`rtw_parse_tbl_bb_pg()`), parse regulatory limits (`rtw_parse_tbl_txpwr_lmt()`), cross-reference missing HT/VHT 5 GHz limits, then compute per-rate final power in `rtw_phy_get_tx_power_index()`.
  - RF access supports direct and SIPI paths via `rtw_phy_read_rf*()` and `rtw_phy_write_rf_reg*()`.
- Dependencies/integration: uses `main.h` state (`hal`, `dm_info`, `efuse`, `sar`, regulatory state), invokes firmware helpers for RA/RSSI/adaptivity updates, and consumes chip callbacks for false alarm stats, CCK PD, CFO, DPK, power tracking, and TX-path configuration.
- Risks:
  - Table parsing is highly data-driven; malformed table entries or wrong condition matching can silently skip required register writes.
  - TX power calculation combines base, per-rate offset, regulatory limit, SAR, DPD adjustments, and remnant corrections; sign mistakes or wrong rate-section mapping would directly affect RF output.
  - `rtw_phy_get_tx_power_limit()` walks `cch_by_bw`; stale bandwidth-channel bookkeeping from `main.c` would yield wrong limits.
  - DIG damping logic depends on rolling histories and magic thresholds, making regressions hard to reason about without runtime traces.
- Study notes: the best reading order is `rtw_phy_init()` -> `rtw_phy_dynamic_mechanism()` -> DIG helpers -> table parsers -> TX power functions. This file owns most of the driver’s radio calibration and runtime tuning policy.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/phy.h`
- Purpose: PHY public header declaring exported PHY helpers, table declaration macros, tx-power configuration record types, and a few inline RFE selection helpers.
- Important symbols:
  - API surface includes runtime control (`rtw_phy_init`, `rtw_phy_dynamic_mechanism`, DIG helpers, CFO parsing), RF accessors, table parsers/loaders, and TX power APIs.
  - `struct rtw_txpwr_lmt_cfg_pair` and `struct rtw_phy_pg_cfg_pair` define the on-disk/in-code schema for power-limit and per-rate power tables.
  - Table declaration macros (`RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_RF_RADIO`, `RTW_DECL_TABLE_BB_PG`, `RTW_DECL_TABLE_TXPWR_LMT`) package static arrays into `struct rtw_table`.
  - `rtw_get_rfe_def()` and `rtw_check_supported_rfe()` are the main helpers for resolving board-specific PHY tables from efuse `rfe_option`.
- Dependencies/integration: extends `main.h` abstractions with PHY-specific declarations; used by chip-specific table definition files and by core code calling PHY services.
- Risks:
  - The macros encode parse callback selection; mixing table data with the wrong macro would misinterpret entries at runtime.
  - `rtw_get_rfe_def()` trusts `efuse->rfe_option` bounds against `rfe_defs_size`; unsupported values fall back to `NULL` and later hard errors.
- Study notes: this header is mostly an interface layer. The inline RFE helpers explain how board-dependent PHY tables are selected before `phy.c` loads them.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/ps.c`
- Purpose: idle/leisure power-save implementation, coordinating IPS, LPS, deep LPS, firmware acknowledgements, and coexistence notifications.
- Key symbols:
  - `rtw_enter_ips()` and `rtw_leave_ips()` manage full idle power transitions around `rtw_core_stop()` / `rtw_core_start()` and HCI link power save toggling.
  - `rtw_power_mode_change()` is the low-level RPWM/CPWM handshake for deep power mode requests; it toggles request bits, optionally adds `POWER_TX_WAKE`, polls for firmware acknowledgement, and dumps firmware debug info on timeout.
  - `rtw_enter_lps()` / `rtw_leave_lps()` wrap `__rtw_enter_lps*` and `__rtw_leave_lps*`, updating `lps_conf`, firmware power mode, HCI link/deep PS state, and coexistence state.
  - `rtw_fw_leave_lps_check_*()` has two sync strategies: wait for a C2H completion if firmware advertises `FW_FEATURE_LPS_C2H`, otherwise poll `REG_TCR` until firmware restores it.
  - `rtw_recalc_lps()` recomputes whether power save is allowed based on the set of VIFs and only enables PS for exactly one station VIF with `cfg.ps`.
- Dependencies/integration: called from watchdog, scan paths, and start/stop flows in `main.c`; depends on HCI deep/link PS callbacks, firmware power-mode commands, coexistence notifications, and register access.
- Risks:
  - Power-save entry/exit relies on tight ordering between firmware commands and HCI-level PS toggles; reordering can send frames with stale PS bits or wedge the device in deep sleep.
  - `rtw_leave_ips()` only restores port registers by iterating VIFs after power-up; any runtime state not encoded in `rtw_vif_port_config()` must be restored elsewhere.
  - `rtw_recalc_lps()` treats any non-station VIF as a hard disqualifier; multi-role changes can unexpectedly force LPS off.
- Study notes: start with `rtw_enter_lps()` and `rtw_power_mode_change()` to understand the split between firmware LPS state and bus-level low-power state. Then read `rtw_recalc_lps()` to see when the core allows those transitions.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/ps.h`
- Purpose: compact power-save header defining PS thresholds, RPWM bit flags, leave-LPS timing constants, and exported PS APIs.
- Important config:
  - `RTW_LPS_THRESHOLD` is the watchdog traffic threshold used by core logic to decide whether PS should stay active.
  - `POWER_MODE_ACK`, `POWER_MODE_PG`, `POWER_TX_WAKE`, and `POWER_MODE_LCLK` describe RPWM request bits consumed by `rtw_power_mode_change()`.
  - `LEAVE_LPS_TRY_CNT` and `LEAVE_LPS_TIMEOUT` bound firmware leave-LPS wait behavior.
- Dependencies/integration: included by core and bus code; connects `main.c` watchdog/start-stop logic and PCI deep-PS handling to the PS implementation.
- Risks: constants here are protocol-level knobs; changing them alters firmware handshake timing and can surface latent race conditions rather than obvious compile failures.
- Study notes: use this header as the reference for the power-save state machine vocabulary before reading `ps.c`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/eeprom.c`
Purpose: shared `mt76` EEPROM/device-tree power-limit support. It loads EEPROM bytes from DT inline data (`mediatek,eeprom-data`), MTD (`mediatek,mtd-eeprom`), or NVMEM (`eeprom` cell), overrides MAC address via `of_get_mac_address`, and derives per-channel/per-rate TX power tables from DT `power-limits` nodes.

Important symbols/configuration: `mt76_get_of_data_from_mtd`, `mt76_get_of_data_from_nvmem`, `mt76_find_power_limits_node`, `mt76_find_channel_node`, `mt76_get_rate_power_limits`, `mt76_eeprom_init`; behavior depends on `CONFIG_MTD`, `CONFIG_OF`, `CONFIG_NL80211_TESTMODE`, and `big-endian` DT property. Integration role: used by chip drivers to populate `dev->eeprom`, MAC address, and `struct mt76_power_limits` before radio registration.

Risks/study notes: MTD path trusts DT offsets/lengths and only does minimal size validation; power-limit parsing is data-driven and easy to misread because RU/path arrays use packed count-prefixed layouts and chipset-specific backoff indexing (`is_mt799x`). `mt76_eeprom_init` returns `!mt76_get_of_eeprom(...)`, so success is `1` rather than conventional `0`, which callers must handle carefully.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mac80211.c`
Purpose: core mac80211/cfg80211 glue for `mt76` PHY/device lifecycle, channel tables, RX/TX bookkeeping, survey/SAR/DFS handling, station state transitions, offchannel notifications, and beacon monitoring. It is the main generic integration layer between `mt76` driver callbacks and Linux wireless stack objects.

Important symbols/configuration: static channel tables (`mt76_channels_*ghz`), `mt76_rates`, `mt76_register_device`/`mt76_register_phy`, `mt76_rx`, `mt76_rx_complete`, `mt76_sta_state`, `mt76_get_survey`, `mt76_get_txpower`, `mt76_init_sar_power`, `mt76_phy_dfs_state`; features gated by `CONFIG_MT76_LEDS`, `CONFIG_PAGE_POOL_STATS`, `CONFIG_MAC80211_MESH`, `CONFIG_NL80211_TESTMODE`. Dependencies: mac80211, cfg80211, page-pool, WED/NPU helpers, and per-chip `drv`/`queue_ops` callbacks.

Risks/study notes: many code paths assume precise state/locking (`dev->mutex`, `rx_lock`, `sta_poll_lock`, RCU) and span multiple PHYs/radios; review `mt76_wcid_cleanup`, A-MSDU assembly/release, PN replay protection, and offchannel nullfunc handling for subtle ordering assumptions. Survey/channel reset logic clears per-channel counters when moving off the main channel, so state transitions matter for regulatory and stats correctness.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mcu.c`
Purpose: generic MCU message transport helpers for all `mt76` chips. It allocates framed SKBs with bus-specific head/tail room, serializes request/response exchange under `dev->mcu.mutex`, supports response waiting/retry, and streams firmware in chunks.

Important symbols/configuration: `__mt76_mcu_msg_alloc`, `mt76_mcu_get_response`, `mt76_mcu_rx_event`, `mt76_mcu_send_and_get_msg`, `mt76_mcu_skb_send_and_get_msg`, `__mt76_mcu_send_firmware`; behavior depends on `struct mt76_mcu_ops` hooks like `mcu_skb_prepare_msg`, `mcu_skb_send_msg`, `mcu_parse_response`, and `max_retry`. Integration role: chip-specific MCU implementations plug into this instead of duplicating queueing/retry/wait logic.

Risks/study notes: retries only happen when a prepared `orig_skb` exists and no MCU reset is in progress; response demux correctness relies entirely on chip-specific `mcu_parse_response`. SDIO has an early `bus_hung`/`MT76_RESET` bailout, so transport semantics differ slightly by bus.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mmio.c`
Purpose: MMIO bus backend for `mt76`. It provides register read/write/rmw/copy operations, reg-pair helpers, IRQ-mask updates, and installs the `MT76_BUS_MMIO` bus ops table into `dev->bus`.

Important symbols/configuration: `mt76_mmio_rr`, `mt76_mmio_wr`, `mt76_mmio_rmw`, `mt76_mmio_write_copy`, `mt76_mmio_read_copy`, `mt76_set_irq_mask`, `mt76_mmio_init`. Dependencies: Linux `readl`/`writel`, tracepoints (`trace_reg_rr`, `trace_reg_wr`), and optional WED IRQ masking (`mtk_wed_device_active`).

Risks/study notes: copy helpers round length up to 4 bytes and do unaligned LE loads/stores, so callers must provision buffers accordingly. IRQ mask updates are serialized by `dev->mmio.irq_lock`; mixed WED/non-WED operation changes which hardware entity actually receives the mask.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76.h`
Purpose: central ABI/header for the `mt76` core. It defines bus/queue/MCU/PHY/device data structures, capability flags, queue-type encodings, helper macros/inlines, exported function prototypes, and shared enums used across all bus/chip implementations.

Important symbols/configuration: `struct mt76_dev`, `mt76_phy`, `mt76_wcid`, `mt76_queue`, `mt76_driver_ops`, `mt76_mcu_ops`, `mt76_queue_ops`, `mt76_rx_status`, `mt76_power_limits`; many compile-time branches cover WED/NPU/testmode. Integration role: this is the contract between generic core (`mac80211.c`, `mcu.c`, `eeprom.c`, `mmio.c`) and chip-specific code like `mt7603`.

Risks/study notes: the header mixes generic-core members with per-chip wrapper macro conventions (`dev->mt76`, `dev->mphy` style), so code review must track whether a function expects `struct mt76_dev *` directly or a chip wrapper. Many helpers rely on RCU, bitfields, and packed queue/status formats; subtle misuse can corrupt state rather than fail loudly.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/Kconfig`
Purpose: Kconfig entry for the MT7603E/MT76x8 driver. It declares `CONFIG_MT7603E` as a tristate, selects `MT76_CORE`, and depends on `MAC80211` and `PCI`.

Integration role: this is the build-time switch that pulls the MT7603 driver into the kernel/module graph. Study note: the help text explicitly covers both PCIe MT7603E and on-SoC MT7628/MT7688 WLAN core support.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/Makefile`
Purpose: object composition for `mt7603e.o`. It links PCI/SoC frontends plus common chip logic (`main/init/mcu/core/dma/mac/eeprom/beacon/debugfs`).

Integration role: maps `CONFIG_MT7603E` to the final composite object. Study note: file ordering suggests init/lifecycle split across `main.c` and `init.c`, with DMA/MAC/MCU/eeprom as separate hardware subsystems.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/beacon.c`
Purpose: MT7603 beacon/CAB handling around TBTT. It refreshes hardware beacon queues, flushes prior CAB/beacon traffic, collects buffered multicast/broadcast frames from mac80211, and programs beacon timing/interrupt state.

Important symbols/configuration: `mt7603_pre_tbtt_tasklet`, `mt7603_update_beacon_iter`, `mt7603_add_buffered_bc`, `mt7603_beacon_set_timer`, `mt7603_mac_stuck_beacon_recovery`. Dependencies: mac80211 beacon/buffered-BC helpers, queue ops, `mt76_csa_check`/`mt76_csa_finish`.

Risks/study notes: beacon handling is highly timing-sensitive and uses tasklet + raw queue locks; watchdog state `beacon_check` can trigger recovery if beacon queue stops draining. CAB batching caps at 8 frames and manually manages MoreData bits per interface tail packet.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/core.c`
Purpose: MT7603 interrupt/core MMIO glue. It re-enables RX interrupts after poll completion, handles top-level IRQ demux for MAC/TX/RX events, schedules NAPI/tasklets, and implements register remapping via `MT_MCU_PCIE_REMAP_2`.

Important symbols/configuration: `mt7603_irq_handler`, `mt7603_rx_poll_complete`, `mt7603_reg_map`. Integration role: bridges the generic `mt76` NAPI/IRQ model to MT7603 register layout and interrupt bits.

Risks/study notes: IRQ handler depends on `MT76_STATE_INITIALIZED` and current `irqmask`; missed mask/state alignment would silently drop work. `mt7603_reg_map` mutates a remap register before access, so callers must treat remapped register access as serialized hardware state, not a pure address calculation.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/debugfs.c`
Purpose: MT7603-specific debugfs surface for reset causes, radio sensitivity/false-CCA, EDCCA toggle, queue dump, and AMPDU histogram stats. It is operator/debug tooling, not datapath logic.

Important symbols/configuration: `mt7603_reset_read`, `mt7603_radio_read`, `mt7603_edcca_set/get`, `mt7603_ampdu_stat_show`, `mt7603_init_debugfs`. Dependencies: generic `mt76_register_debugfs`, `mt76_queues_read`, and device fields like `reset_cause`, `sensitivity`, `ed_monitor_enabled`.

Risks/study notes: writable knobs (`edcca`, `reset_test`, sensitivity controls) directly affect runtime behavior and watchdog paths; they are useful for fault injection and tuning but can perturb normal operation. The reset-cause table is sparse, so index meanings come from external enums not shown here.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/dma.c`
Purpose: MT7603 DMA queue setup and RX/TX completion integration. It maps WMM queues, initializes RX/TX/MCU/beacon/CAB rings, handles MCU-vs-data RX packet dispatch, loopbacks PS-buffered frames, and drives TX cleanup NAPI.

Important symbols/configuration: `mt7603_queue_rx_skb`, `mt7603_dma_init`, `mt7603_dma_cleanup`, `mt7603_poll_tx`, `mt7603_init_rx_queue`, `mt7603_rx_loopback_skb`. Dependencies: generic DMA helpers (`mt76_dma_attach`, `mt76_init_*queue`, `mt76_queue_*`), RX parser `mt7603_mac_fill_rx`, MCU response handling.

Risks/study notes: RX dispatch hinges on descriptor packet types (`PKT_TYPE_*`); malformed descriptors fall through to free. Loopback PS buffering rewrites queue/QoS info from TXD content, so TX descriptor correctness is security- and correctness-relevant for power-save behavior.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.c`
Purpose: MT7603 EEPROM/OTP loading and calibration merge. It reads base EEPROM via shared `mt76_eeprom_init`, optionally reads efuse blocks into `otp`, merges selected cal-free bytes into EEPROM when DT requests it, validates chip IDs, and derives MAC/antenna capability.

Important symbols/configuration: `mt7603_efuse_read`, `mt7603_efuse_init`, `mt7603_apply_cal_free_data`, `mt7603_eeprom_init`; DT property `mediatek,eeprom-merge-otp` controls merge behavior. Integration role: chip bring-up depends on this before DMA/MCU init so MAC address and antenna mask are known.

Risks/study notes: efuse logic treats all-ones/invalid reads as empty 16-byte blocks and keeps going; merge is selective and skips some bytes on MT7628. Antenna capability is inferred from EEPROM bitfields and `is_mt7688()`, so bad EEPROM contents directly change chainmask and downstream TX-power math.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.h`
Purpose: MT7603 EEPROM layout/constants. It enumerates byte offsets for MAC, NIC config, RSSI offsets, power tables, calibration fields, and defines bit masks for RX/TX path count fields.

Integration role: used by `eeprom.c`, `init.c`, and `mcu.c` to interpret raw EEPROM bytes and build MCU configuration payloads. Study note: offsets are a hard ABI with firmware/hardware; `MT_TX_POWER_GROUP_SIZE_5G`/`GROUPS_5G` indicate structured but not fully decoded 5 GHz tables.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/init.c`
Purpose: MT7603 hardware bring-up/registration. It defines `mt7603_drv_ops`, initializes TMAC templates, DMA scheduler, PHY/MAC registers, LED callbacks, regulatory notifier, TX power defaults, and wraps bus ops with chip-specific register remapping before calling generic `mt76_register_device`.

Important symbols/configuration: `mt7603_drv_ops`, `mt7603_init_hardware`, `mt7603_dma_sched_init`, `mt7603_phy_init`, `mt7603_mac_init`, `mt7603_register_device`, `mt7603_unregister_device`. Dependencies: EEPROM, DMA, MCU, MAC helpers, generic registration flow, optional LED support.

Risks/study notes: this file is dense with magic register programming; much of the device ABI is encoded only as constants and write ordering. `dev->mt76.bus` is replaced with wrapped `rr/wr/rmw` callbacks after saving original `bus_ops`, so later register access semantics differ from raw bus semantics.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mac.c`
Purpose: MT7603 MAC datapath/control implementation. It handles WTBL programming, RX descriptor decoding, TXWI construction, TX status parsing, airtime polling, PS/SMPS state, aggregation setup, watchdog/reset logic, EDCCA/sensitivity tuning, and the periodic MAC work loop.

Important symbols/configuration: `mt7603_mac_fill_rx`, `mt7603_mac_write_txwi`, `mt7603_fill_txs`, `mt7603_mac_add_txs`, `mt7603_wtbl_*`, `mt7603_mac_watchdog_reset`, `mt7603_mac_work`, `mt7603_edcca_check`, `mt7603_false_cca_check`. Dependencies: generic `mt76` TX status and RX aggregation APIs, MT7603 descriptor/register definitions, mac80211 station/airtime helpers.

Risks/study notes: this is the highest-risk file because it mixes hardware descriptor ABI, queue/reset sequencing, and adaptive RF behavior. The watchdog/reset path disables queues/NAPI/tasklets, tears down DMA state, conditionally resets PSE, and restarts scheduling; race analysis should focus here, along with RX parser bounds checks and rate-set/TSF-based TXS reconstruction.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mac.h`
Purpose: MT7603 MAC descriptor/register bitfield definitions. It specifies RXD/RXV, TXD, TXS field masks, packet types, header formats, and rate encodings used by `dma.c`, `mac.c`, and MCU/channel code.

Integration role: forms the binary-layout contract for DMA descriptors and tx status reports. Study note: nearly every datapath decode/encode path depends on these masks being exact; review alongside `mt7603_mac_fill_rx` and `mt7603_mac_write_txwi`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/main.c`
Purpose: MT7603 mac80211 operations table and high-level runtime behavior. It implements start/stop, interface add/remove, channel change, BSS/config/filter updates, station add/remove/PS/key handling, AMPDU actions, rate-table updates, TX entry point, and module registration.

Important symbols/configuration: `mt7603_ops`, `mt7603_start/stop`, `mt7603_set_channel`, `mt7603_config`, `mt7603_bss_info_changed`, `mt7603_sta_add/remove`, `mt7603_set_key`, `mt7603_ampdu_action`, `mt7603_tx`. Dependencies: generic `mt76` helpers (`mt76_sta_state`, `mt76_get_txpower`, `mt76_sw_scan`, `mt76_get_survey`, etc.) plus MT7603 MAC/MCU routines.

Risks/study notes: vif/WCID allocation uses reserved WTBL slots near the top of the table and manually mirrors MAC/BSSID registers, so cleanup symmetry matters. `mt7603_set_key` explicitly rejects unsupported ciphers and per-STA RX GTK for adhoc/mesh, which is a notable functional limitation.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mcu.c`
Purpose: MT7603-specific MCU protocol and firmware download. It frames MCU TXDs, parses sequence-matched responses, downloads firmware based on chip revision, exposes restart/EEPROM sync/channel/tx-power commands, and marks MCU hangs for watchdog recovery.

Important symbols/configuration: `mt7603_mcu_skb_send_msg`, `mt7603_mcu_parse_response`, `mt7603_load_firmware`, `mt7603_mcu_init`, `mt7603_mcu_set_eeprom`, `mt7603_mcu_set_channel`, `mt7603_mcu_set_tx_power`; firmware filenames vary by `is_mt7628()` and silicon revision. Integration role: all runtime channel/power changes and initial firmware boot go through this file.

Risks/study notes: firmware download flow depends on exact register polling/order and a trailer appended to the firmware blob; failures set `mcu_hang` and feed the MAC watchdog path. `mt7603_mcu_set_eeprom` pushes a curated subset of EEPROM bytes rather than the whole blob, so missing fields here would cause silent MCU/PHY misconfiguration.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mcu.h`
Purpose: MT7603 MCU wire-format and command ID definitions. It defines packed TX/RX MCU headers, queue IDs, firmware base address, query/set types, and command/event enums for firmware download and runtime control.

Integration role: consumed by `mt7603/mcu.c` when constructing packets and selecting command IDs. Study note: the packed/aligned layout is binary-interface critical; fields like `seq`, `cid`, `ext_cid`, and `ext_cid_ack` map directly to the response-matching logic in `mt7603_mcu_parse_response`.

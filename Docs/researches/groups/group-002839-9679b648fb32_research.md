## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/main.c`
Purpose: primary `mac80211` ops implementation for MT7915/MT7916/MT798x, covering bring-up/shutdown, interface and station lifecycle, channel/config changes, key management, TX path selection, statistics, TSF control, ethtool exposure, and radar/WED hooks.

Important symbols/configuration: `mt7915_ops` is the integration point exported to `mac80211`. Core lifecycle flows are `mt7915_run()`, `mt7915_start()`, `mt7915_stop()`, and `mt7915_set_channel()`. Interface/peer state is managed through `mt7915_add_interface()`, `mt7915_remove_interface()`, `mt7915_mac_sta_add()`, `mt7915_mac_sta_event()`, and `mt7915_mac_sta_remove()`. OMAC/WCID assignment policy lives in `get_omac_idx()` and `mt76_wcid_alloc()` usage. Runtime behavior is shaped by flags such as `MT76_STATE_RUNNING`, `IEEE80211_CONF_MONITOR`, `IEEE80211_OFFLOAD_ENCAP_4ADDR`, `MT_WCID_FLAG_4ADDR`, and `MT_WCID_FLAG_HDR_TRANS`.

Dependencies: this file is mostly orchestration over `mt76`, `mac80211`, and MCU helpers from `mcu.c`. It calls firmware-facing routines like `mt7915_mcu_add_bss_info()`, `mt7915_mcu_add_sta()`, `mt7915_mcu_set_txpower_sku()`, `mt7915_mcu_set_chan_info()`, and `mt7915_mcu_set_thermal_protect()`, plus MAC/register helpers such as `mt7915_mac_set_timing()`, `mt7915_mac_reset_counters()`, and `mt7915_mac_update_stats()`.

Integration role: this is the driver’s policy layer. It translates `mac80211` callbacks into MCU state updates, WTBL/WCID bookkeeping, delayed watchdog work, and per-band/device behavior for single-band vs DBDC operation. It also bridges WED offload stats and forwarding-path setup back into Linux networking APIs.

Risks and study notes: `mt7915_add_interface()` has a visible partial-failure hazard: after `mt7915_mcu_add_dev_info()` and bitmap updates, a later `mt76_wcid_alloc()` failure returns `-ENOSPC` without rolling back the MCU/device-info change or masks. Many operations assume strict sequencing between `bss_info`, `sta_rec`, and TX/RX offload state; `mt7915_bss_info_changed()` explicitly documents some of that ordering. The file is a good starting point for understanding the control-plane flow before diving into TLV encoding in `mcu.c`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mcu.c`
Purpose: firmware protocol engine for MT7915-family chips. It handles firmware download/ownership, MCU message transport, unsolicited event dispatch, and nearly all TLV serialization for BSS, station, rate control, beacon offload, thermal/DFS/txpower, calibration, and WED-related commands.

Important symbols/configuration: firmware image selection is centralized in `fw_name()` / `fw_name_var()`, keyed by chip ID and ADIE SKU. Transport hooks are `mt7915_mcu_send_message()`, `mt7915_mcu_parse_response()`, and `mt7915_mcu_rx_event()`. Major state builders are `mt7915_mcu_add_bss_info()`, `mt7915_mcu_add_sta()`, `mt7915_mcu_add_rate_ctrl()`, `mt7915_mcu_add_beacon()`, and `mt7915_mcu_add_inband_discov()`. Bring-up is `mt7915_mcu_init_firmware()` / `mt7915_mcu_init()`. Runtime control spans `mt7915_mcu_set_chan_info()`, `mt7915_mcu_set_txpower_sku()`, `mt7915_mcu_set_thermal_throttling()`, `mt7915_mcu_rdd_background_enable()`, and `mt7915_mcu_set_obss_spr_*()`.

Dependencies: strong dependence on `mt76_connac` MCU helpers, `mac80211` capability structures, cfg80211 channel/BSS iteration, EEPROM/calibration helpers, and low-level MAC/register helpers. The file also depends on ABI structs/constants from `mcu.h` and chip policy/state from `mt7915.h`.

Integration role: this is the driver/firmware boundary. `main.c` decides when state changes happen; `mcu.c` encodes the exact wire format and chooses whether commands go to WM or WA queues. It also feeds firmware-originated async events back into cfg80211/mac80211 via radar, CSA, color-change, and thermal notifications.

Risks and study notes: TLV ordering is explicitly firmware-dependent in several places, especially `mt7915_mcu_add_sta()`. Timeout handling in `mt7915_mcu_parse_response()` escalates directly into device recovery by setting `MT76_MCU_RESET` and queueing `reset_work`, so message latency bugs become reset behavior. There is a likely field overwrite bug in `mt7915_mcu_sta_he_tlv()`: `he->dcm_rx_max_nss` is assigned twice, and the second assignment uses `CAP8_DCM_MAX_RU_MASK`, which suggests a different destination field may have been intended. For repeater/MUAR paths, `mt7915_mcu_add_bss_info()` issues MUAR config calls without checking their return values before continuing.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mcu.h`
Purpose: packed firmware ABI definition header for the MT7915 MCU interface. It provides command enums, event/notification structs, BSS/station TLV payload layouts, txpower/rate/thermal/SER constants, and serialization size limits used by `mcu.c`.

Important symbols/configuration: `struct mt7915_mcu_thermal_ctrl`, `struct mt7915_mcu_rdd_report`, `struct mt7915_mcu_background_chain_ctrl`, `struct mt7915_mcu_tx`, `struct mt7915_mcu_muru_stats`, and the `bss_info_*` structs define on-wire layouts. Important enums include firmware log selectors, TWT agreement commands, WA parameter commands, MMPS modes, rate parameter selectors, txpower feature IDs, SPR actions, thermal control IDs, BF/MURU/SER commands, and beacon sub-TLV tags. Buffer sizing is guarded by `MT7915_MAX_BEACON_SIZE`, `MT7915_MAX_BSS_OFFLOAD_SIZE`, and `MT7915_BSS_UPDATE_MAX_SIZE`.

Dependencies: includes `../mt76_connac_mcu.h` and relies on shared macros/types from `mt7915.h` such as `MT7915_SKU_RATE_NUM`, `IEEE80211_NUM_ACS`, and `MT_TXD_SIZE`.

Integration role: this header is the MCU contract shared across compile units. `mcu.c` uses it to build/parse messages; `main.c` indirectly depends on these layouts through calls into `mcu.c`. Because most structs are `__packed`, this file is ABI-critical rather than just descriptive.

Risks and study notes: these layouts are brittle by design. Any field reorder, alignment change, or size-macro drift can silently break firmware interop. The size macros are especially important because allocation in `mcu.c` assumes they cover the maximum serialized TLV set; adding a new TLV requires auditing these constants. This file is best studied alongside the matching builder/parsing functions in `mcu.c`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mmio.c`
Purpose: chip-specific MMIO support layer. It defines register/offset/remap tables for MT7915, MT7916, and MT7986 variants; wraps bus read/write/RMW with remap logic; sets up WED memory/IRQ integration; and implements interrupt demultiplexing plus MMIO-side device probe.

Important symbols/configuration: `mt7915_reg`, `mt7916_reg`, `mt7986_reg` and the corresponding `*_offs` / `*_reg_map` tables capture per-chip address spaces. Access wrappers are `mt7915_rr()`, `mt7915_wr()`, `mt7915_rmw()`, and `mt7915_memcpy_fromio()`, backed by `mt7915_reg_map_l1()`, `mt7915_reg_map_l2()`, and `__mt7915_reg_remap_addr()`. IRQ flow is `mt7915_irq_handler()` plus `mt7915_irq_tasklet()`. WED setup is `mt7915_mmio_wed_init()`. Probe entry is `mt7915_mmio_probe()`.

Dependencies: depends on `mt76` MMIO/bus abstractions, DMA/NAPI helpers, WED APIs, tasklets, and tracepoints. It also uses driver callbacks implemented elsewhere such as `mt7915_queue_rx_skb()`, `mt7915_rx_check()`, `mt7915_set_channel()`, and station event hooks.

Integration role: this file is the hardware-facing substrate below the main driver logic. It hides address remapping and variant-specific register layouts from the rest of the driver, and it wires RX/TX/MCU rings into the `mt76` interrupt/NAPI model.

Risks and study notes: remapped register accesses are serialized with `reg_lock`, so any high-frequency path that misses the direct-map tables will pay locking/remap overhead. The IRQ tasklet contains a dense matrix of queue-specific conditions that differ across chip generations, so RX ring regressions are likely to surface here first. WED support is also highly variant-specific, with token bits and ring bases changing by chip family.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mt7915.h`
Purpose: central shared driver header for the MT7915 family. It defines firmware/EEPROM filenames, queue sizes, token counts, thermal/txpower constants, core device/phy/vif/sta structures, helper inlines, and function prototypes used across the driver.

Important symbols/configuration: key constants include `MT7915_MAX_INTERFACES`, WTBL/token/ring sizes, firmware image names, EEPROM sizes, thermal thresholds, and `MT7915_RTS_LEN_THRES`. Core types are `struct mt7915_sta`, `struct mt7915_vif`, `struct mt7915_phy`, `struct mt7915_dev`, and `struct mt7915_twt_flow`. Inline helpers like `mt7915_hw_phy()`, `mt7915_hw_dev()`, `mt7915_ext_phy()`, `mt7915_wtbl_size()`, `mt7915_eeprom_size()`, and `mt7915_check_adie()` encode common driver invariants.

Dependencies: includes `../mt76_connac.h` and `regs.h`, and exports prototypes for functions implemented across `main.c`, `mcu.c`, MAC/DMA/EEPROM code, debugfs, and platform/PCI backends.

Integration role: this is the glue contract for the entire driver. The first-field/union layout of `struct mt7915_dev` and the first-field placement of `struct mt7915_vif` / `struct mt7915_sta` are relied on by casting and container-of patterns throughout the code.

Risks and study notes: several structure layout assumptions are non-negotiable. `struct mt7915_dev` explicitly requires the `mt76_dev`/`mt76_phy` union first, and `struct mt7915_sta` / `struct mt7915_vif` similarly depend on their first embedded objects for casting. Array sizes and queue enums drive many fixed-size tables elsewhere; changing them requires broad audit. This header is the best map of persistent driver state before tracing specific control paths.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/pci.c`
Purpose: PCI transport entry point for MT7915-family devices, including dual-HIF pairing, BAR mapping setup, IRQ registration, WED-aware probe flow, and driver registration/removal.

Important symbols/configuration: device matching is split between `mt7915_pci_device_table` (main devices `0x7915`, `0x7906`) and `mt7915_hif_device_table` (secondary HIF devices `0x7916`, `0x790a`). Secondary-function tracking uses global `hif_list`, `hif_lock`, and `hif_idx`. Pairing logic is `mt7915_pci_init_hif2()` / `mt7915_pci_get_hif2()`. Main bring-up is `mt7915_pci_probe()`, with secondary-only handling in `mt7915_pci_hif2_probe()`.

Dependencies: relies on MMIO probe/setup from `mmio.c`, WFSYS reset and device registration from elsewhere in the driver, Linux PCI APIs, DMA mask setup, and optional WED attach/detach.

Integration role: this is the OS-facing probe/remove layer for PCI SKUs. It allocates the `mt76` device, initializes MMIO, arranges IRQ delivery, optionally attaches WED, and associates a second HIF function when present before calling `mt7915_register_device()`.

Risks and study notes: the HIF2 pairing model is global and order-sensitive, using a recognition register plus `hif_idx`; that is workable but easy to break in multi-device or unusual probe-order scenarios. There is also a visible refcount/logic smell in `mt7915_pci_probe()`: `mt7915_pci_init_hif2()` is called before `mt7915_mmio_wed_init()`, and then called again if WED is not used, potentially discarding the first returned `hif2` reference. Study this file together with `mmio.c` to understand how PCIe interrupt topology and optional second HIF support are assembled.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mcu.h`
- Purpose: defines MT7615/MT7663 MCU command and event wire formats, firmware-state enums, and small control TLVs used by the driver/firmware boundary.
- Important symbols: `struct mt7615_mcu_txd` is the legacy MCU TX descriptor; `struct mt7615_uni_txd` is the unified firmware-v3 command header with `s2d_index` and `option` bits controlling routing, ACK, and set/query semantics; `struct mt7615_mcu_rxd` is the base RX event header.
- Important payloads/config: `enum` SKU indices map per-rate power entries; `struct mt7615_mcu_rdd_report` is a large DFS/radar report layout; `struct mt7615_roc_tlv` carries remain-on-channel parameters; `FW_STATE_*` and `DBDC_TYPE_*` encode firmware readiness and dual-band feature classes.
- Dependencies/integration: includes `mt76_connac_mcu.h`; consumed by bus-specific MCU init/send paths and testmode/DFS/ROC code.
- Risks: these packed, endian-tagged structs are ABI-sensitive; any field/order mistake breaks firmware interop, especially large nested radar pulse arrays and `option` bit interpretation.
- Study notes: track which callers still use legacy `mt7615_mcu_txd` versus unified `mt7615_uni_txd`; firmware version gates in `mt7615.h` are relevant when reading command paths.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mmio.c`
- Purpose: provides MMIO register maps for MT7615E/MT7663E, wraps bus register access with remapping, handles top-level IRQ/tasklet flow, and probes/registers MMIO-backed devices.
- Important symbols: `mt7615e_reg_map[]` and `mt7663e_reg_map[]` translate logical base IDs from `regs.h`; `mt7615_irq_handler()` masks interrupts and schedules `mt7615_irq_tasklet()`; `__mt7615_reg_addr()` routes high addresses through `mt7615_reg_map()`.
- Integration role: `mt7615_mmio_probe()` allocates `mt76_dev`, clones `mt7615_ops`, installs custom bus ops (`rr/wr/rmw`), requests IRQ, optionally enables MT7663 PCIe IRQs, then calls `mt7615_register_device()`.
- Dependencies: relies on `mt7615.h`, `regs.h`, `mac.h`, shared mt76 MMIO helpers, and tracepoints from `../trace.h`.
- Risks: interrupt masking/unmasking is subtle; MCU error interrupt handling diverges between MT7663 and older chips, and missed/incorrect masks would stall NAPI or suppress reset recovery.
- Study notes: read this together with `pci.c`, `soc.c`, and `pci_mac.c` to see how reset work is triggered from MCU error bits.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mt7615.h`
- Purpose: central private header for the MT7615 family, defining device/PHY/STA/VIF state, firmware filenames/versions, queue sizes, power-management helpers, and the public cross-file function surface.
- Important symbols/config: firmware path macros distinguish MT7615, MT7622, and MT7663 offload/non-offload images; `struct mt7615_dev` embeds `struct mt76_dev`/`mt76_phy` first and holds bus ops, PM, coredump, reset state, firmware version, and queued work.
- Core data structures: `struct mt7615_phy` tracks channel/noise/DFS/ROC/testmode state; `struct mt7615_sta` stores WCID, rates, airtime, and probing state; `struct mt7615_mcu_ops` abstracts firmware-family-specific operations.
- Dependencies/integration: includes `mt76_connac_mcu.h` and `regs.h`; nearly every driver translation unit depends on these declarations and inline helpers like `mt7615_firmware_offload()`, `mt7615_wtbl_size()`, and `mt7615_tx_mcu_int_mask()`.
- Risks: layout comments like “must be first” matter for `container_of`/casting; the duplicated `mt7615_reg_map()` prototype is harmless but noisy; many paths depend on `fw_ver` and chip detection being set correctly.
- Study notes: this is the best entry point for understanding object model and cross-file responsibilities before drilling into per-bus or MCU code.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mt7615_trace.h`
- Purpose: declares a tracepoint class and event for MT7615 token-related MAC TX free activity.
- Important symbols: `DECLARE_EVENT_CLASS(dev_token)` captures `wiphy_name` and `token`; `DEFINE_EVENT(dev_token, mac_tx_free, ...)` instantiates the concrete event.
- Dependencies: pulls in `<linux/tracepoint.h>` and `mt7615.h`; uses `mt76_hw(dev)->wiphy` naming to associate events with the device.
- Integration role: paired with `trace.c` to emit dynamic tracepoints for debugging token lifecycle/freeing.
- Risks: tracepoint schemas are ABI-like for tooling; field renames or type changes break consumers.
- Study notes: lightweight file; useful mainly when correlating TX token handling with reset or completion paths.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci.c`
- Purpose: implements PCI transport binding for MT7615/MT7663/MT7611, including probe/remove and PCI suspend/resume.
- Important symbols: `mt7615_pci_device_table[]` matches device IDs; `mt7615_pci_probe()` enables BAR0, allocates a single IRQ vector, forces 32-bit DMA, disables ASPM, picks the proper reg map, then delegates to `mt7615_mmio_probe()`.
- Power-management flow: suspend wakes PM if needed, optionally asks firmware to suspend HIF, disables NAPI/tasklet/worker, resets DMA, waits for PDMA idle, optionally enables sleep protection on MT7663, saves PCI power state, and hands control to firmware; resume reverses that and may report PDMA needing reinit.
- Dependencies: tight coupling with shared PM helpers in `mt76_connac_*`, MMIO helpers, and firmware-offload gating from `mt7615.h`.
- Risks: suspend/resume ordering is fragile; `mt7615_pci_suspend()` disables queues/tasklets before full recovery certainty, and restore path must re-enable NAPI and potentially clear HIF suspend correctly.
- Study notes: compare with SDIO/USB suspend code to see how much more state MMIO/PCI must preserve explicitly.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci_init.c`
- Purpose: performs PCI/MMIO hardware bring-up and higher-level device registration/unregistration.
- Important symbols: `mt7615_pci_init_work()` retries `mt7615_mcu_init()` on `-EAGAIN`; `mt7615_init_hardware()` clears pending interrupts, initializes EEPROM and DMA, sets `MT76_STATE_INITIALIZED`, and allocates the reserved global WCID.
- Integration role: `mt7615_register_device()` initializes common device state, LED callbacks, optional MT7622 WMAC support, hardware, mac80211 registration, thermal support, async MCU init work, txpower tables, optional ext PHY, and debugfs.
- Dependencies: uses `mac.h`, `eeprom.h`, `mt76_register_device()`, and many prototypes from `mt7615.h`.
- Risks: async MCU initialization means parts of the device exist before firmware is ready; teardown relies on `mt7615_wait_for_mcu_init()` to decide whether `mt7615_mcu_exit()` is safe.
- Study notes: this file is the lifecycle bridge between transport probe and runtime functionality.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci_mac.c`
- Purpose: contains MMIO-specific TX preparation details, DMA reset, MCU/HIF reset signaling, and the main SER-style reset recovery workqueue.
- Important symbols: `mt7615_write_fw_txp()` fills firmware TXP metadata for MT7615 MMIO; `mt7615_tx_prepare_skb()` allocates a token, optionally updates sampled rates, emits TXWI via `mt7615_mac_write_txwi()`, and chooses FW-vs-HW TXP formatting based on chip.
- Reset flow: `mt7615_mac_reset_work()` stops mac80211 queues, marks reset states, cancels MAC/ROC work, drains queues, disables worker/NAPI, notifies firmware via `mt7615_hif_int_event_trigger()`, performs DMA/token reset if firmware reports `RESET_DONE`, then re-enables datapath, wakes queues, restores beacons, and restarts periodic MAC work.
- Dependencies: uses `../dma.h`, `mac.h`, MCU helpers/macros, PM mutex wrappers, and register definitions from `regs.h`.
- Risks: recovery correctness depends on bit-level MCU handshake (`STOP_PDMA`, `RESET_DONE`, `RECOVERY_DONE`, `NORMAL_STATE`); races with concurrent TX/NAPI/work items are the main failure surface.
- Study notes: this is the best file for understanding MT7615 error recovery semantics and how firmware participates in host reset.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/regs.h`
- Purpose: defines the MT7615-family register namespace, logical base IDs, remap helpers, and a large set of bitfields/macros spanning HIF, DMA, MAC, WTBL, MIB, EFUSE, LED, UDMA, and antenna/PTA blocks.
- Important symbols/config: `enum mt7615_reg_base` aligns with transport-specific `reg_map[]`; macros like `MT_HIF()`, `MT_WF_RMAC()`, `MT_WTBL_OFF()` convert logical blocks into chip-specific addresses using `dev->reg_map`.
- Integration role: shared low-level contract for all MT7615-family C files; bus code uses it for IRQ/DMA/reset, MAC code for WTBL/rate programming, EEPROM code for EFUSE, and testmode for RF/antenna control.
- Dependencies: assumes in-scope `dev`; combines Linux bitfield macros (`BIT`, `GENMASK`, `FIELD_PREP` at call sites) with chip-specific constants.
- Risks: duplicated macro names like `MT_HIF0_MIN_QUOTA` are context-sensitive; wrong base table selection or misuse of `dev->reg_map` yields silent register corruption.
- Study notes: do not read linearly; group by subsystem when studying, especially HIF/interrupt, WTBL, and UDMA/SDIO blocks.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/sdio.c`
- Purpose: binds the MT7663 SDIO variant, defines SDIO-specific worker/interrupt parsing, and handles SDIO suspend/resume.
- Important symbols: `mt7663s_table[]` matches SDIO ID `0x7603`; `mt7663s_txrx_worker()` wraps the shared SDIO worker in connac PM ref/unref; `mt7663s_parse_intr()` reads raw interrupt status from `MCR_WHISR` into generic `mt76s_intr`.
- Probe flow: clones `mt7615_ops`, allocates an `mt76_dev`, sets `mt7663_usb_sdio_reg_map`, initializes the SDIO core via `mt76s_init()`/`mt76s_hw_init()`, allocates RX/TX queues, creates a real-time-ish TX/RX worker, and delegates registration to `mt7663_usb_sdio_register_device()`.
- Dependencies: uses `../sdio.h`, shared USB/SDIO TX paths from `usb_sdio.c`, and MCU init from `sdio_mcu.c`.
- Risks: PM and worker interactions are easy to get wrong; suspend disables several SDIO workers and clears `MT76_READING_STATS`, so resume paths depend on correct worker restoration and firmware ownership control.
- Study notes: this transport reuses a large amount of USB/SDIO-common logic; study it alongside `usb_sdio.c` and `sdio_mcu.c`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/sdio_mcu.c`
- Purpose: implements SDIO-specific MCU transport, SDIO ownership handoff, and firmware initialization for MT7663S.
- Important symbols: `mt7663s_mcu_send_message()` fills the MCU header then queues raw MCU skbs on `MT_MCUQ_WM`; `__mt7663s_mcu_drv_pmctrl()` and `mt7663s_mcu_fw_pmctrl()` toggle SDIO FW/driver ownership via `WHLPCR`.
- Scheduler setup: `mt7663s_mcu_init_sched()` reads PSE/PLE quotas and TX descriptor word count to populate `sdio->sched`.
- Integration role: `mt7663s_mcu_init()` installs `struct mt76_mcu_ops`, ensures driver ownership, optionally restarts MCU if firmware already looks ready, loads firmware, clones/overrides `dev->mcu_ops` PM callbacks, initializes scheduler state, and marks MCU running.
- Dependencies: depends on SDIO register accessors from `../sdio.h`, common firmware loader `__mt7663_load_firmware()`, and message framing from `mt7615_mcu_fill_msg()`.
- Risks: ownership transitions are timing-sensitive and guarded by polling; failure leaves PM state bits inconsistent and can block all later SDIO traffic.
- Study notes: the split between `dev->mt76.mcu_ops` and `dev->mcu_ops` matters: the former is transport framing, the latter is high-level command family operations.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/soc.c`
- Purpose: supports the MT7622 on-SoC WMAC variant using platform-device probing and syscon-backed infracfg access.
- Important symbols: `mt7622_wmac_init()` only activates on `is_mt7622()` and resolves the `mediatek,infracfg` phandle into `dev->infracfg`; `mt7622_wmac_probe()` maps MMIO resources and delegates to `mt7615_mmio_probe()`.
- Integration role: exposes `mt7622_wmac_driver`, which is conditionally registered from `mmio.c` module init when `CONFIG_MT7622_WMAC` is enabled.
- Dependencies: relies on device tree, syscon/regmap, and the same MMIO core as PCI.
- Risks: initialization is shallow but platform data correctness is external; missing `mediatek,infracfg` phandle is fatal for MT7622 only.
- Study notes: this file mainly proves the driver family spans PCI and SoC-instantiated MMIO with minimal divergence.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/testmode.c`
- Purpose: implements mt76 testmode hooks for TX power, frequency offset, antenna control, RX enable, register backup/restore, and statistics export.
- Important symbols: `tm_change_map[]` maps internal change bits to generic `MT76_TM_ATTR_*`; `mt7615_tm_set_tx_power()` builds a firmware request from EEPROM power data and optional test overrides; `mt7615_tm_set_state()` handles transition side effects.
- Hardware control: `mt7615_tm_reg_backup_restore()` saves/restores MAC/RF antenna-switch registers; `mt7615_tm_set_tx_antenna()` rewrites RF interface and antenna switch registers per chain mask; `mt7615_tm_set_rx_enable()` toggles ARB RX state.
- Dependencies: uses `eeprom.h`, `mcu.h`, many `regs.h` macros, and generic mt76 testmode structures.
- Risks: direct RF/MAC register poking is invasive; backup allocation failure silently disables restore support, and state transitions assume only OFF/IDLE/TX_FRAMES flows visible here.
- Study notes: this file is useful for understanding per-chain power indexing and antenna mux programming, not just user testmode behavior.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/trace.c`
- Purpose: instantiates the tracepoints declared in `mt7615_trace.h`.
- Important symbols: `CREATE_TRACE_POINTS` before including `mt7615_trace.h`.
- Dependencies/integration: Linux tracepoint build machinery; no runtime logic beyond exporting trace definitions into the module.
- Risks: none beyond standard tracepoint compile-time coupling.
- Study notes: only relevant if following trace events from `mt7615_trace.h`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb.c`
- Purpose: binds the MT7663 USB variant, provides USB register I/O helpers, and handles USB probe/disconnect/suspend/resume.
- Important symbols: `mt7663u_rr/wr/rmw/copy` translate register and bulk memory accesses into vendor USB control requests; `mt7663u_probe()` clones `mt7615_ops`, overrides `ops->stop`, resets the device, initializes USB core state, powers firmware on if needed, allocates MCU/data queues, then calls `mt7663_usb_sdio_register_device()`.
- Integration role: shares most TX datapath and hardware init with SDIO through `usb_sdio.c`; only control-path transport and probe/PM differ here.
- Dependencies: uses `mac.h`, `mcu.h`, `regs.h`, common mt76 USB helpers, and `mt7663u_mcu_init()/mt7663u_mcu_power_on()` from `usb_mcu.c`.
- Risks: USB control paths are serialized by `usb_ctrl_mtx`; probe power-on logic depends on interpreting `MT_CONN_ON_MISC` correctly and sets `MT76_STATE_POWER_OFF` for restart handling later.
- Study notes: compare with SDIO to see how the same chip family shares reg maps and MAC logic across very different buses.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb_mcu.c`
- Purpose: implements USB-specific MCU message transport and firmware power-on/init for MT7663U.
- Important symbols: `mt7663u_mcu_send_message()` adds MCU headers, chooses endpoint (`INBAND_CMD` vs `AC_BE` for scatter firmware download), prepends length, pads to 4 bytes, and submits a bulk transfer; `mt7663u_mcu_power_on()` sends a vendor power-on request and polls firmware power state.
- Integration role: `mt7663u_mcu_init()` installs transport MCU ops, enables firmware-download routing via `MT_UDMA_TX_QSEL`, restarts/powers firmware if the device came up in `POWER_OFF`, loads firmware, disables FW-DL routing, and marks MCU running.
- Dependencies: `__mt7663_load_firmware()`, `mt7615_mcu_restart()`, and register macros from `regs.h`.
- Risks: message framing is endpoint-sensitive and length/padding-sensitive; incorrect `POWER_OFF` state handling would brick post-resume or warm-boot initialization.
- Study notes: this is the transport counterpart to `sdio_mcu.c`; the high-level MCU command set is shared, only framing and power ownership differ.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb_sdio.c`
- Purpose: hosts logic shared by MT7663 USB and SDIO for register maps, TXWI/TX status handling, dynamic rate programming, DMA scheduler init, and common registration.
- Important symbols: `mt7663_usb_sdio_reg_map[]` supplies absolute register bases for non-MMIO transports; `mt7663_usb_sdio_tx_prepare_skb()` writes a USB/SDIO TXWI in skb headroom, registers a packet ID, and pads payloads appropriately; `mt7663_usb_sdio_rate_work()` drains deferred WTBL rate updates.
- Rate/control path: `mt7663_usb_sdio_set_rates()` directly edits WTBL and LPON TSF state for sampling/probing; `mt7663_usb_sdio_tx_status_data()` polls stations on TX-status notifications.
- Initialization role: `mt7663_usb_sdio_init_hardware()` loads EEPROM and allocates the global WCID; `mt7663_usb_sdio_register_device()` sets up `rate_work`, registers mac80211, adjusts TX headroom/fragment capability for USB SG support, queues MCU init work, initializes txpower, and debugfs.
- Risks: direct WTBL writes require mutex protection and polling around `MT_WTBL_UPDATE_BUSY`; error handling in `tx_prepare_skb()` must remove `pktid` on pad failure to avoid leaking status slots.
- Study notes: this file is the shared heart of the MT7663 non-PCI datapath; read it before transport-specific USB/SDIO wrappers.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac.h`
- Purpose: common connac-family header defining packet types, PM/coredump/shared TXP formats, chip-detection helpers, and common helper APIs used across mt76 drivers.
- Important symbols/config: `enum rx_pkt_type`, transport header sizes (`MT_USB_TXD_SIZE`, `MT_SDIO_TAIL_SIZE`, etc.), `struct mt76_connac_pm`, `struct mt76_connac_coredump`, and the dual `mt76_connac_fw_txp`/`mt76_connac_hw_txp` layout union.
- Integration role: provides chip predicates like `is_mt7663()`, `is_mt7615()`, `is_connac_v1()`, `is_mt76_fw_txp()` that govern many runtime branches in the MT7615 files.
- PM helpers: inline `mt76_connac_pm_ref/unref/skip_fw_pmctrl`, mutex wrappers, and IRQ re-enable helper are the common synchronization surface seen throughout PCI/SDIO paths.
- Risks: shared helpers encode family-wide assumptions; for example `is_mt76_fw_txp()` chooses TXP layout, so chip ID misdetection corrupts DMA descriptors.
- Study notes: this is the family contract beneath MT7615-specific code; the PM struct and chip predicates are especially important.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac2_mac.h`
- Purpose: defines Connac2-era TX/RX descriptor fields, radiotap decode bitfields, CT metadata constants, and queue/port enums.
- Important symbols: detailed `MT_TXD*`, `MT_TXS*`, `MT_RXD*`, `MT_PRXV_*`, and `MT_CRXV_*` macros describe the hardware descriptor layout consumed by generic connac MAC code.
- Integration role: used heavily by `mt76_connac_mac.c` for TXWI construction, TX status parsing, RX rate decoding, and HE radiotap generation.
- Dependencies: pure macro/enum header; assumes Linux bitfield helpers.
- Risks: descriptor-bit definitions are effectively hardware ABI; any bad field mask shifts parsing/writing across the entire family.
- Study notes: keep this paired with `mt76_connac_mac.c`; alone it is reference material, not control flow.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.c`
- Purpose: implements Connac3 HE/EHT radiotap decoding helpers from RX vector words into mac80211 `skb` metadata.
- Important symbols: `mt76_connac3_mac_decode_he_radiotap_ru()` maps RU allocation codes to `NL80211_RATE_INFO_HE_RU_ALLOC_*`; `mt76_connac3_mac_decode_he_mu_radiotap()` appends HE-MU radiotap blocks; `mt76_connac3_mac_decode_eht_radiotap()` builds TLV-style EHT and EHT-USIG radiotap data.
- Dependencies: relies on bit definitions from `mt76_connac3_mac.h`, `mt76_connac.h`, and kernel radiotap structs/constants.
- Integration role: exported helpers for newer connac3 devices, included here because the repository subset shares common mt76 code beside MT7615.
- Risks: radiotap encoding is detail-heavy; incorrect RU, NSS, GI, or beamforming mapping yields misleading sniffed metadata rather than immediate driver failure.
- Study notes: notable comment documents intentional zero-based NSS for interoperability with iwlwifi/Wireshark expectations.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.h`
- Purpose: declares Connac3 descriptor/bitfield macros and enums for TX/RX/TXS/radiotap decoding.
- Important symbols: defines newer RXD layout differences (`MT_RXD1_NORMAL_WLAN_IDX`, multi-bit band index, shifted HT control/QoS fields), HE/EHT CRXV fields, and updated TXD/TXS layouts.
- Integration role: consumed by `mt76_connac3_mac.c` and presumably newer Connac3 driver implementations outside this prompt.
- Dependencies: macro-only hardware ABI header.
- Risks: field names overlap conceptually with Connac2 but not always in bit position; mixing headers or assuming identical layouts would break parsing.
- Study notes: compare against `mt76_connac2_mac.h` to understand how descriptor formats evolved across hardware generations.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mac.c`
- Purpose: implements common connac-family runtime helpers: PPE threshold generation, PM wake/queue/dequeue, TXP build/unmap, TX queue init, TXWI writing, TX status parsing, HE radiotap decode, reverse header translation, RX rate decode, aggregation kick-off, and token cleanup.
- Important symbols: `mt76_connac_write_hw_txp()` formats DMA buffer pointers for hardware TXP; `mt76_connac2_mac_write_txwi()` is the core shared TXWI builder for 802.3/802.11; `mt76_connac2_mac_fill_txs()` and `mt76_connac2_mac_add_txs_skb()` interpret TXS into rate/stats/ACK feedback.
- RX/monitor path: `mt76_connac2_mac_decode_he_radiotap()` and friends translate PRXV/CRXV vectors into radiotap; `mt76_connac2_reverse_frag0_hdr_trans()` reconstructs 802.11 headers for mesh RX when hardware leaves 802.3 form.
- PM/token role: `mt76_connac_pm_wake()`, `mt76_connac_power_save_sched()`, and `mt76_connac2_tx_token_put()` are shared infrastructure directly used by MT7615 PCI/SDIO code.
- Risks: this file centralizes descriptor interpretation across multiple chips; branches on `is_connac2()`, `is_mt7663()`, `is_mt7915()`, and bus type mean subtle family regressions are easy if one layout assumption changes.
- Study notes: for MT7615-family study, focus on `mt76_connac_pm_*`, `mt76_connac_write_hw_txp()`, `mt76_connac2_mac_write_txwi()`, and TXS/RX-rate decode paths that the transport-specific files call.

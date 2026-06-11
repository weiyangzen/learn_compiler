## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mt7925.h`
Purpose: primary MT7925 device header defining queue sizes, EEPROM/token limits, MCU event/TLV layouts, tx power tables, and the public function surface shared across PCI/USB/MAC/MCU/regulatory code.

Important symbols/configuration: ring sizes (`MT7925_TX_RING_SIZE`, `MT7925_RX_RING_SIZE`), EEPROM/token sizing, ROC/test/regulatory enums, packed MCU TLVs (`mt7925_roc_grant_tlv`, beacon loss/RSSI monitor), tx/rx queue IDs, CLC/EEPROM structs, and the large `mt7925_txpwr` per-rate power table. It also exposes conversion helpers (`to_rssi`, `to_rcpi`) and all major driver entry points.

Dependencies/integration: builds on shared `mt792x.h` state and `regs.h` register definitions, and ties into mac80211/cfg80211 types throughout prototypes. This file is the ABI contract across `pci*.c`, `usb.c`, MCU handlers, debugfs, regulatory logic, and testmode.

Risks/study notes: many `__packed` firmware-facing structs mean layout drift is dangerous; queue IDs and token counts must stay consistent with DMA setup; the header already shows MT7925-specific MLO/ROC/CLC/EHT support, so it is a good map of feature surface before reading implementations.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci.c`
Purpose: PCIe transport driver for MT7925E covering probe/remove, MMIO register remapping, DMA queue setup, IRQ wiring, and suspend/resume.

Important symbols/configuration: PCI IDs `0x7925` and `0x0717`; module param `disable_aspm`; custom MMIO remap path via `__mt7925_reg_addr`, `mt7925_reg_map_l1/l2`; `mt7925_dma_init` allocates band0, MCU WM, firmware-download TX rings plus MCU/data RX rings. Probe installs `mt76_driver_ops`, `mt792x_hif_ops`, and `mt792x_irq_map`.

Dependencies/integration: depends on shared mt76 DMA helpers, mt792x PM/reset helpers, MAC/MCU entry points from other MT7925 files, and shared PCI bus ops. It is the glue that adapts generic `mt792x_dev` to PCIe transport specifics and hands off higher-level registration to `mt7925_register_device()`.

Risks/study notes: suspend/resume sequencing is delicate: it waits for HIF idle/resume events, disables NAPI/interrupts, toggles deep sleep, and falls back to full reset on timeout. Register remap backup/restore is stateful and easy to misuse if concurrent register access assumptions are violated.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci_mac.c`
Purpose: PCIe-specific TX preparation, token cleanup, and full MAC reset/recovery flow.

Important symbols/configuration: `mt7925e_tx_prepare_skb()` allocates a token, optionally requests TX status every `HZ/4` per station, writes TXWI via `mt7925_mac_write_txwi()`, and fills `mt76_connac_hw_txp`. `mt7925_tx_token_put()` drains the token IDR. `mt7925e_mac_reset()` tears down NAPI/worker state, resets WPDMA, re-enables transport, reloads firmware/EEPROM/MAC, then restarts PHY.

Dependencies/integration: called from PCI driver ops and reset paths; depends on shared token accounting, PM control, firmware loader, EEPROM setup, and MAC init routines.

Risks/study notes: reset path assumes ordering across IRQ disable, NAPI disable, token destruction, DMA reset, firmware reload, and worker re-enable. Token leaks or mismatched TXWI cache ownership would surface here.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci_mcu.c`
Purpose: PCIe-specific MCU message send path and MCU subsystem initialization.

Important symbols/configuration: `mt7925_mcu_send_message()` wraps `mt7925_mcu_fill_message()`, sets MCU timeout to `3 * HZ`, and routes firmware scatter downloads to `MT_MCUQ_FWDL` otherwise to `MT_MCUQ_WM`. `mt7925e_mcu_init()` installs `mt76_mcu_ops`, toggles PM ownership, disables PCIe L0s, runs firmware, and cleans the FWDL queue.

Dependencies/integration: sits between generic mt76 MCU APIs and MT7925 queue topology; used by PCI hif ops from `pci.c`.

Risks/study notes: queue selection is command-sensitive, so wrong `cmd` encoding would misroute traffic. The init sequence couples transport PM ownership with firmware boot; failures here propagate into probe/reset.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regd.c`
Purpose: MT7925 regulatory/CLC handling, including country updates, 6 GHz/5.9 GHz/EHT capability masking, and notifier integration.

Important symbols/configuration: module param `disable_clc`; `mt7925_regd_clc_supported()` disables CLC on USB or via param; `mt7925_regd_be_ctrl()` toggles `dev->has_eht` based on ACPI MTCL config or firmware CLC BE-control data; `mt7925_regd_channel_update()` disables channels and adds `IEEE80211_CHAN_NO_EHT`; `mt7925_mcu_regd_update()` serializes MCU CLC/domain/SAR updates.

Dependencies/integration: depends on shared ACPI SAR helpers, wiphy/mac80211 regulatory callbacks, `mt7925_mcu_set_clc()`, `mt7925_mcu_set_channel_domain()`, and SAR programming. It bridges firmware country logic with kernel channel flags and EHT capability exposure.

Risks/study notes: `clc_chan_conf` and `has_eht` are mutated based on both ACPI and firmware-provided tables, so reasoning about final channel availability requires both sources. Suspend-aware deferral (`regd_change`) means updates may be intentionally delayed until resume.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regd.h`
Purpose: public declarations for MT7925 regulatory helpers.

Important symbols/configuration: exposes update, notifier, init, country-change, BE-control, and CLC support functions.

Dependencies/integration: includes `mt7925.h`, so consumers get full device/type visibility. Used by probe/init/resume and regulatory callback setup code elsewhere.

Risks/study notes: minimal header; the key point is that regulatory state is treated as an MT7925-specific subsystem, not purely generic `mt792x`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regs.h`
Purpose: MT7925-specific register and bitfield definitions layered on top of shared `mt792x_regs.h`.

Important symbols/configuration: MDP RX routing/filter bits, WFDMA interrupt masks, HIF remap registers (`MT_HIF_REMAP_L1/L2`), WFSYS reset register, WTBL update control, and MT7925-specific RX/TX interrupt aggregation macros.

Dependencies/integration: consumed heavily by `pci.c`, DMA code, MAC init, and WTBL operations. It extends shared register space with chip-specific MMIO layout details required for remapped access.

Risks/study notes: remap macros are central to PCI MMIO correctness; the `CONFIG_MT76_DEV` conditional on `MT_HIF_REMAP_BASE_L2` means debug/developer builds can alter address translation behavior.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/testmode.c`
Purpose: driver-private testmode command/query plumbing over nl80211/mac80211 testmode.

Important symbols/configuration: defines MT7925-specific nested attributes, fixed response size `MT7925_EVT_RSP_LEN`, `mt7925_tm_set()` for mode switching and raw MCU command send, and `mt7925_tm_query()` for synchronous query/response extraction.

Dependencies/integration: depends on generic mt76 testmode enable/state checks, firmware testmode command structs from `mcu.h`, and monitor-mode gating in mac80211.

Risks/study notes: the code copies raw request structs directly into firmware command buffers and inspects `req->padding` as a command selector, so ABI expectations are rigid. Testmode forces PM off when entering test mode; failure paths could leave PM/test state mismatched if extended later.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/usb.c`
Purpose: USB transport driver for MT7925U covering device IDs, probe, MCU send/init, reset, and USB PM suspend/resume.

Important symbols/configuration: USB IDs for MediaTek and Netgear variants; `mt7925u_mcu_send_message()` chooses in-band vs firmware-download endpoints, prepends USB/SDIO header, pads to 4-byte boundary, and submits bulk transfer. Probe installs USB-specific `mt76_driver_ops`/`mt792x_hif_ops`, allocates MCU/data queues, powers on firmware, and sets `hw->max_tx_fragments` from USB SG support.

Dependencies/integration: depends on shared USB helpers in `mt792x_usb.c`, generic registration via `mt7925_register_device()`, shared RX/TX handlers, and common PM/reset callbacks.

Risks/study notes: resume has SER/suspend-marker logic that may trigger DMA reinit; USB reset path is more self-contained than PCI because it fully stops RX/TX URBs and reboots WFSYS. `disable_hub_initiated_lpm = 1` signals transport sensitivity.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x.h`
Purpose: shared MT792x family state/model header defining core structs, firmware names, PM/reset hooks, MLO helpers, inline conversions, and cross-transport APIs.

Important symbols/configuration: feature bits (`MT792x_CHIP_CAP_*`), firmware/patch filenames, `mt792x_link_sta`/`mt792x_sta`/`mt792x_vif`/`mt792x_phy`/`mt792x_dev`, `mt792x_hif_ops`, `mt792x_irq_map`, MLO-aware inline accessors, PM wrapper macros, and transport-specific helper prototypes for USB/PCIe.

Dependencies/integration: every MT792x/MT7925 file depends on this contract. It is the shared object model connecting mt76 core, mac80211, firmware PM ownership, regulatory state, scan/ROC work, and per-transport ops.

Risks/study notes: many helpers rely on lockdep/RCU assumptions around MLO link dereference; `mt792x_dev` bitfields pack a lot of cross-subsystem state, so reset/PM/regulatory interactions are easiest to understand from this file first.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.c`
Purpose: ACPI SAR/MTCL table loader and interpreter for dynamic/geo power limits and country-list-derived 6 GHz/5.9 GHz/11be config.

Important symbols/configuration: `mt792x_acpi_read()` reads ACPI package objects into byte tables; `mt792x_init_acpi_sar()` populates `phy.acpisar`; `mt792x_init_acpi_sar_power()` applies default or clipped SAR powers per cfg80211 range; `mt792x_acpi_get_flags()` translates ACPI flags into chip command bits; `mt792x_acpi_get_mtcl_conf()` combines v3 BE map and legacy 6G/5.9G map into one config word.

Dependencies/integration: depends on struct layouts from `mt792x_acpi_sar.h`, device region from cfg80211, and consumers in regulatory/tx power code.

Risks/study notes: table parsing is versioned and partially optional, with silent fallback to NULL tables. The MTCL return value is a packed bitfield interpreted elsewhere, so follow both producer and consumer when studying regulatory behavior.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.h`
Purpose: data-layout header for ACPI SAR/MTCL/flag tables.

Important symbols/configuration: limits/macros for table sizes and ACPI method names, packed structs for dynamic SAR, geo SAR, country lists (including v3 with BE bits), flags, and the aggregate `mt792x_acpi_sar`.

Dependencies/integration: consumed only by ACPI SAR parsing and users of parsed `phy->acpisar`.

Risks/study notes: this is firmware/ACPI ABI, so exact field layout matters. The include guard still says `__MT7921_ACPI_SAR_H`, which is historical naming rather than file scope.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_core.c`
Purpose: shared family core for tx entry, stop/remove/chanctx operations, TSF, ethtool stats, PM wrappers, firmware capability probing, firmware loading, and wiphy setup.

Important symbols/configuration: interface combinations; `mt792x_tx()` with MLO address rewriting and PM-aware queueing; `mt792x_init_wiphy()` advertises CNM-dependent ROC/chanctx support and EHT/HE AMPDU limits; `mt792x_get_mac80211_ops()` disables real chanctx/ROC ops when firmware lacks `MT792x_FW_CAP_CNM`; `mt792x_load_firmware()` loads patch plus RAM image and enables WoWLAN.

Dependencies/integration: central glue between mac80211, mt76, firmware capabilities discovered from the firmware trailer, PM ownership helpers, and transport-independent device lifecycle.

Risks/study notes: this file hides substantial behavior behind PM wrappers and capability-driven op patching, so effective mac80211 behavior depends on firmware metadata, not just compile-time code. MLO header address rewriting in `mt792x_tx()` is a subtle path worth tracing with callers.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_debugfs.c`
Purpose: shared debugfs helpers exposing TX AMPDU/AMSDU stats, queue depths, and PM timing knobs.

Important symbols/configuration: `mt792x_tx_stats_show()`, `mt792x_queues_acq()`, `mt792x_queues_read()`, PM awake/doze accounting, and idle-timeout get/set helpers.

Dependencies/integration: reads MIB counters through shared MAC helpers and queue state through mt76 structures; intended to be wired by chip-specific debugfs registration.

Risks/study notes: these are read-mostly observability paths, but they do take the device mutex for some reads. Queue accounting mixes hardware queue inspection with software queue structs, which is useful when reconciling backpressure issues.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_dma.c`
Purpose: shared MT792x DMA/IRQ engine for interrupt handling, tasklet dispatch, queue prefetch config, DMA enable/disable/reset, RX/TX NAPI polling, and WFSYS reset.

Important symbols/configuration: `mt792x_irq_handler()` and `mt792x_irq_tasklet()` mask/ack interrupts then schedule NAPI by queue class; `mt792x_dma_prefetch()` has chip-family-specific ring prefetch layouts; `mt792x_dma_enable()` programs WFDMA globals and interrupt masks; `mt792x_wpdma_reset()`/`mt792x_wpdma_reinit_cond()` coordinate queue cleanup plus optional subsystem reset.

Dependencies/integration: used by both PCI probe/reset paths and shared PM wake paths; depends on `irq_map` supplied by transport-specific probe code.

Risks/study notes: interrupt masking/unmasking is tightly coupled to NAPI completion callbacks; wrong `irq_map` values would break completion routing. The `mt792x_dma_need_reinit()` check feeds low-power wake recovery and is a critical resume stability hook.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_mac.c`
Purpose: shared MAC-side periodic work, timing setup, MIB/stat collection, RX WCID resolution, assoc RSSI tracking, channel busy accounting, reset scheduling, and PM work items.

Important symbols/configuration: `mt792x_mac_work()` watchdog; `mt792x_mac_set_timeing()` adjusts SIFS/slot/timeout based on band and coverage class; `mt792x_mac_update_mib_stats()` accumulates tx/rx/beamforming/AMSDU/AMPDU counters; `mt792x_update_channel()` fills survey airtime; `mt792x_pm_wake_work()` and `mt792x_pm_power_save_work()` control PM transitions.

Dependencies/integration: consumes register definitions from `mt792x_regs.h`, shared PM helpers, and mt76 survey/stat frameworks. It is the main place where hardware counters become mac80211-visible statistics.

Risks/study notes: stats are cumulative software accumulators built from read-to-clear or read-once hardware counters, so call cadence matters. Reset scheduling is intentionally deferred through workqueue and blocked during suspend/full reset.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_regs.h`
Purpose: shared register map and bit definitions for MT792x-family MAC, DMA, MIB, PM, USB, and PCIe blocks.

Important symbols/configuration: WFDMA queues and interrupt bits, MAC timing/MIB/AIRTIME registers, WTBL addressing, PM ownership registers, firmware state bits, USB UDMA controls, and various reset/status registers.

Dependencies/integration: foundational to every implementation file in this subset. The register naming structure mirrors hardware blocks (`TMAC`, `RMAC`, `MIB`, `WFDMA`, `UDMA`, `CONN_ON`), making it the register-reference companion to the shared logic.

Risks/study notes: some macros overlap family generations and transports, so consumers often gate behavior with `is_mt7925()`/`is_connac2()`. Understanding DMA/PM/reset flows requires cross-reading this file with `mt792x_dma.c` and `mt792x_usb.c`.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_trace.c`
Purpose: tracepoint instantiation unit for MT792x tracing.

Important symbols/configuration: defines `CREATE_TRACE_POINTS`, includes `mt792x_trace.h`, and exports the `lp_event` tracepoint symbol.

Dependencies/integration: pairs with the trace header; no business logic, only tracepoint materialization.

Risks/study notes: tiny file, but required for trace infrastructure linkage. If tracing is absent at runtime, look for users of `lp_event` elsewhere rather than here.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_trace.h`
Purpose: trace event definition header for MT792x low-power state events.

Important symbols/configuration: declares `TRACE_EVENT(lp_event)` carrying wiphy name plus `lp_state`, with formatted output of `"lp ready"` vs `"lp not ready"`.

Dependencies/integration: depends on `mt792x.h` for device typing and `mt76_hw(dev)->wiphy` naming. Included by the trace instantiation unit and any callers.

Risks/study notes: only one tracepoint is defined here, so trace coverage in this subset is very narrow.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_usb.c`
Purpose: shared USB transport helpers for MT792x, including vendor register access, power-on, WFDMA/UDMA init, WFSYS reset, init reset, disconnect, and stop paths.

Important symbols/configuration: USB register accessors (`mt792xu_rr/wr/rmw/copy`); `mt792xu_mcu_power_on()`; `mt792xu_wfdma_init()` and DMA quota/prefetch programming; per-chip USB WFSYS reset descriptors (`mt7921_wfsys_desc`, `mt7925_wfsys_desc`); `mt792xu_dma_init()` and `mt792xu_wfsys_reset()`.

Dependencies/integration: used directly by `mt7925/usb.c` through its bus ops and hif ops. Bridges generic `mt792x_dev` with USB vendor requests and UDMA programming.

Risks/study notes: reset logic differs by chip, with MT7925 using dedicated CBTOP/WFSYS done addresses. Endpoint reset options and RX event EP4 switching are transport quirks worth tracing for USB stability/debugging.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/Kconfig`
Purpose: build-time configuration for MT7996 PCIe support and optional NPU support.

Important symbols/configuration: `MT7996E` selects `MT76_CONNAC_LIB`, `WANT_DEV_COREDUMP`, and `RELAY`; depends on `MAC80211` and `PCI`. `MT7996_NPU` is gated on `MT7996E` plus `NET_AIROHA_NPU`.

Dependencies/integration: drives compilation of the mt7996 object list and optional NPU code in the Makefile.

Risks/study notes: `select WANT_DEV_COREDUMP` and `select RELAY` explain why later debugfs/coredump code assumes those subsystems may exist.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/Makefile`
Purpose: build recipe for the MT7996 driver objects.

Important symbols/configuration: core module `mt7996e.o` is composed from `pci.o init.o dma.o eeprom.o main.o mcu.o mac.o debugfs.o mmio.o`; `npu.o` and `coredump.o` are conditional on `CONFIG_MT7996_NPU` and `CONFIG_DEV_COREDUMP`.

Dependencies/integration: directly reflects source-level subsystem partitioning: DMA, EEPROM, MCU, debugfs, and optional coredump/NPU.

Risks/study notes: useful map for prioritizing code reading order and for spotting that coredump support is compile-time optional despite Kconfig selecting devcoredump support upstream.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/coredump.c`
Purpose: MT7996 firmware crash dump capture and submission, including optional firmware memory dumping.

Important symbols/configuration: module param `coredump_memdump`; static memory-region layout tables; `mt7996_coredump_new()` stamps GUID/timestamp after checking firmware dump state; `mt7996_coredump_build()` assembles metadata, firmware state, PC/LR stacks, and optional memory dump into a `devcoredump` payload; register/unregister allocate and free crash buffers.

Dependencies/integration: uses `devcoredump`, device registers for assert state and stack logs, and struct definitions from `coredump.h`. It is enabled only when compiled with devcoredump support.

Risks/study notes: memory dump size is precomputed from static layouts, so layout correctness is critical. Stack collection temporarily stops/resumes call-stack recording in non-exception mode, which is a subtle firmware interaction.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/coredump.h`
Purpose: public data structures and compile-time API surface for MT7996 coredump support.

Important symbols/configuration: packed dump payload structs (`mt7996_coredump`, `mt7996_coredump_mem`), memory region/header descriptions, and `CONFIG_DEV_COREDUMP` stubs.

Dependencies/integration: included by coredump implementation and any caller submitting or initializing dumps.

Risks/study notes: the header cleanly degrades to no-op inline stubs when devcoredump is disabled, so call sites do not need their own `#ifdef`s.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/debugfs.c`
Purpose: MT7996 debugfs surface for recovery testing, firmware logging, queue/state inspection, radar emulation, TWT stats, RF register access, and per-station fixed-rate injection.

Important symbols/configuration: writable toggles for implicit TXBF and WM/WA firmware logging; `sys_recovery` debugfs node triggers SER levels or firmware assert; relayfs-backed binary firmware log capture; queue and tx-stat readers; `radar_trigger` and `rdd_monitor`; per-link `fixed_rate` parser for direct rate control.

Dependencies/integration: depends on many MT7996 MCU/MAC helpers, `relay`, cfg80211 DFS helpers, and debugfs/mac80211 debugfs integration.

Risks/study notes: several knobs are explicitly dangerous (`sys_recovery`, forced radar, firmware crash, fixed rate). This file is excellent for feature discovery because it exposes many hidden MCU control paths not obvious from datapath code alone.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/dma.c`
Purpose: MT7996 DMA subsystem setup/reset covering queue topology, WED/NPU/RRO variants, interrupt mapping, prefetch configuration, and DMA start/stop.

Important symbols/configuration: `mt7996_dma_config()` maps logical RX/TX/MCU queues to interrupt bits and hardware ring IDs by chip variant; `mt7996_dma_prefetch()` programs ring SRAM windows; `mt7996_dma_init()` allocates all queues with substantial branching for hif2, WED, WA presence, HWRRO, NPU, and band layout; `mt7996_dma_reset()` does a full queue cleanup/reset/restart.

Dependencies/integration: depends on mt76 DMA helpers, WED/NPU infrastructure, chip-variant helpers, and later MAC/MCU code that assumes these queue IDs/rings exist.

Risks/study notes: this is a high-complexity file with many variant branches. Queue topology changes significantly across MT7996/7992/7990, single vs dual PCIe, WA presence, WED, HWRRO, and NPU, so tracing one concrete deployment path is essential.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.c`
Purpose: MT7996 EEPROM/efuse/default-bin loading and hardware-capability extraction.

Important symbols/configuration: `mt7996_check_eeprom()` validates chip ID; `mt7996_eeprom_name()` selects fallback blob by chip/FEM/variant; `mt7996_eeprom_load()` chooses flash/ext-eeprom/efuse/default-bin path and reads blocks through MCU; `mt7996_eeprom_parse_hw_cap()` derives path/rx-path/NSS/band support/chainmasks and copies MAC address; helper accessors compute target power, per-band rate delta, and background-radar availability.

Dependencies/integration: depends on firmware blobs, MCU EEPROM/config fetch helpers, chip-variant enums, and later PHY capability setup.

Risks/study notes: capability derivation is a merge of EEPROM defaults and MCU chip-config overrides, so final NSS/path/EHT state may differ from raw EEPROM. Fallback to default bin is intentional and common enough that `eeprom_mode` matters when debugging odd capabilities.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.h`
Purpose: MT7996 EEPROM field definitions and small helpers.

Important symbols/configuration: EEPROM offsets for chip/version/MAC/Wi-Fi config/rate deltas/target powers; bitfields for per-band path/rx-path/NSS/band-select/FEM config; helper functions for 5 GHz and 6 GHz channel-group indexing.

Dependencies/integration: consumed by `eeprom.c` and any power/channel code needing field decoding.

Risks/study notes: offset/bitfield correctness is central because higher-level capability parsing is purely table-driven from these macros.

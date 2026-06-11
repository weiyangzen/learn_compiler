## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/regs.h`
- Purpose: hardware register map for MT7915/MT7916/MT798x WMAC paths; defines physical bases, per-band offsets, interrupt bits, DMA rings, MCU state registers, AFE/ADIE/SPI controls, and firmware debug/status windows.
- Important symbols: `struct mt7915_reg_desc`, `enum reg_rev`, `enum offs_rev`, `__REG()`/`__OFFS()` indirection, large macro families like `MT_WFDMA*`, `MT_MIB_*`, `MT_WF_RFCR*`, `MT_TOP_*`, `MT_ADIE_*`. These abstract generation-specific register layout differences through tables in `dev->reg`.
- Dependencies: assumes Linux bitfield helpers (`BIT`, `GENMASK`, `FIELD_PREP`) and device fields such as `dev->reg`, `dev->q_id`, `dev->wfdma_mask`, `dev->q_int_mask`; used by runtime code rather than standalone.
- Integration role: foundational ABI layer for `soc.c`, testmode, DMA/IRQ handling, firmware exception reporting, and analog/clock/power sequencing on SoC variants.
- Risks: macro-only interface hides side effects and device context requirements; many addresses differ by chip generation or band; some counters are documented clear-on-read, so misuse can race firmware statistics collection.
- Study notes: follow the address-space groups first (`PLE/PSE`, `MDP`, `TMAC/RMAC`, `WFDMA`, `TOP/CONN_INFRA`, `ADIE/SPI`), then read call sites to see which fields are configuration versus status/polling.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/soc.c`
- Purpose: MT7981/MT7986 SoC WMAC bring-up/shutdown path, including reset, GPIO/pinctrl selection, CONNINFRA setup, ADIE SPI access, efuse-based calibration, PLL/clock enable, WFSYS power-up, and platform-driver probe/remove.
- Important symbols: SPI helpers `mt76_wmac_spi_read/write/rmw`, sequencing functions like `mt7986_wmac_enable()`, `mt7986_wmac_disable()`, ADIE calibration/patch paths for 7975 vs 7976, and platform entrypoints `mt798x_wmac_probe/remove`.
- Dependencies: platform resources 0/1/2, reset controller `"consys"`, pinctrl states `"default"`/`"dbdc"`, reserved memory for EMI base, and many register macros from `regs.h`; depends on common `mt7915_mmio_probe`, WED init, IRQ handler, and device registration.
- Integration role: this is the SoC-specific bootstrap layer that makes the generic MT7915/MT7916 core usable on MT798x integrated Wi-Fi hardware before normal MAC/MCU code runs.
- Risks: heavy use of polling timeouts and magic register writes; subtle branch differences by SoC and ADIE type; one notable detail is `mt798x_wmac_sku_setup()` returns `0` even if SPI reads failed after `goto out`, which can mask setup errors.
- Study notes: read top-down as a power sequence: reset -> GPIO -> lockup release -> CONNINFRA -> SKU/ADIE detection -> ADIE config/calibration -> subsystem clocks -> WFSYS wake/power -> firmware-visible SKU update.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/testmode.c`
- Purpose: implements NL80211 testmode support for MT7915 PHYs: entering/leaving test state, TX/RX frame test flows, continuous TX, frequency offset, TX power control, slot/IPG timing, and statistics dumping.
- Important symbols: state handlers `mt7915_tm_set_state()`, `mt7915_tm_set_params()`, `mt7915_tm_dump_stats()`, register backup/override in `mt7915_tm_reg_backup_restore()`, MCU command emitters using `struct mt7915_tm_cmd`, and RF-test flow `mt7915_tm_set_tx_cont()`.
- Dependencies: common MT76 testmode state/attrs, MCU command helpers, rate helpers like `cfg80211_calculate_bitrate()`, and register macros from `regs.h`; interacts with monitor VIF and MAC timing registers.
- Integration role: bridges userspace testmode controls to firmware ATE/RF-test commands and direct register overrides needed for controlled manufacturing or lab testing.
- Risks: mixes direct register mutation with firmware test commands; backup storage is lazily allocated and restored only on OFF transitions; TX length/IPG math depends on current rate/channel state and can silently mis-shape traffic if inputs are inconsistent.
- Study notes: separate “MCU-only” operations (`ATE_CTRL`, `RF_TEST`) from “direct register” operations (`TMAC`, `AGG`, `RFCR`) to understand which behavior is firmware-mediated versus host-forced.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/testmode.h`
- Purpose: packed wire-format definitions for MT7915 testmode MCU/RF-test commands and small enums used by `testmode.c`.
- Important symbols: `struct mt7915_tm_cmd`, its substructures (`trx`, `freq_offset`, `slot_time`, `clean_txq`), `struct mt7915_tm_rf_test`, `struct tm_tx_cont`, and enums for MAC TRX type, RF operation mode, and TAM arbiter mode.
- Dependencies: Linux packed layout and little-endian types; consumed directly by `mt76_mcu_send_msg()` calls, so binary layout matters.
- Integration role: header-level ABI between host driver and firmware test/ATE command handlers.
- Risks: packed unions make field alignment and size assumptions strict; any firmware/layout drift breaks command interpretation without compile-time detection.
- Study notes: compare each `param_idx` or RF function index in `testmode.c` with the matching payload struct here.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/Kconfig`
- Purpose: Kconfig surface for MT7921 family buses and shared core.
- Important symbols/config: `MT7921_COMMON` selects `MT792x_LIB` and coredump support; bus-specific `MT7921E`/`MT7921S`/`MT7921U` depend on `PCI`/`MMC`/`USB` and `MAC80211`.
- Dependencies: standard kernel Kconfig symbols plus `MT76_SDIO` and `MT792x_USB`.
- Integration role: controls which transport frontends and shared objects are built; `CONFIG_NL80211_TESTMODE` later influences `Makefile`.
- Risks: none in logic, but feature availability is split across transport choices and may hide code paths during review/testing.
- Study notes: this file is the build-time topology for the MT7921 subtree: one common core plus three bus frontends.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/Makefile`
- Purpose: object composition for MT7921 builds across common core and bus-specific frontends.
- Important symbols/config: `mt7921-common-y := mac.o mcu.o main.o init.o debugfs.o`; testmode is conditional on `CONFIG_NL80211_TESTMODE`; `mt7921e`, `mt7921s`, `mt7921u` each add transport-specific objects.
- Dependencies: Kconfig symbols from `Kconfig`.
- Integration role: shows architectural split: common MAC/MCU/mac80211 logic in `mt7921-common.o`, transport glue in PCI/SDIO/USB modules.
- Risks: conditional inclusion means testmode code is absent unless enabled, which affects symbol reachability and review expectations.
- Study notes: useful quick map of which files belong to platform-agnostic logic versus bus glue.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/debugfs.c`
- Purpose: debugfs controls and introspection for register access, firmware logging, TX stats, runtime PM, deep sleep, chip reset, TX power tables, and SDIO scheduler quota.
- Important symbols: `fops_regval`, `fops_fw_debug`, `fops_pm`, `fops_ds`, `fops_reset`, `mt7921_txpwr()`, `mt7921_init_debugfs()`.
- Dependencies: common mutex wrappers `mt792x_mutex_acquire/release`, MCU helpers for fw log/deep sleep/chip config, and txpower structure layout from `mt7921.h`.
- Integration role: operator-facing diagnostics layer; lets developers inspect firmware-reported TX power SKU tables and toggle power-management behaviors without changing code.
- Risks: raw register write access via debugfs can destabilize hardware; PM toggles are disabled on USB only, so other transports still rely on correct runtime ordering; chip reset path has dual behavior depending on written value.
- Study notes: `txpower_sku` output is one of the clearest places to inspect how EEPROM/user/TMAC power tables are compared in practice.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/init.c`
- Purpose: device initialization beyond transport bring-up: thermal hwmon registration, regulatory/channel-domain update, MAC init, firmware/eeprom/bootstrap retry loop, and asynchronous final registration work.
- Important symbols: `mt7921_regd_update()`, `mt7921_mac_init()`, `mt7921_init_hardware()`, `mt7921_init_work()`, `mt7921_register_device()`.
- Dependencies: hwmon/thermal framework, regulatory callbacks, MCU helpers (`mt7921_mcu_set_clc`, `mt7921_mcu_set_eeprom`), common mt76/connac init utilities, and workqueue/timer infrastructure.
- Integration role: turns a transport-attached `mt792x_dev` into a registered mac80211 device, wiring work items, PM state, SAR, wiphy capabilities, and deferred firmware init.
- Risks: hardware init retries reset the chip but stop after fixed count; `init_work` logs failures and returns without rollback, so partial initialization state matters during debugging.
- Study notes: this file is the lifecycle pivot from “transport is alive” to “mac80211-visible wireless device exists”.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mac.c`
- Purpose: RX/TX datapath helpers, TX status/free processing, station airtime polling, reset/coredump work, and USB/SDIO TX preparation/completion logic.
- Important symbols: `mt7921_mac_wtbl_update()`, `mt7921_mac_fill_rx()`, `mt7921_mac_add_txs()`, `mt7921_mac_tx_free()`, `mt7921_rx_check()`, `mt7921_queue_rx_skb()`, `mt7921_mac_reset_work()`, `mt7921_usb_sdio_tx_prepare_skb()`.
- Dependencies: connac2 RX/TX descriptor helpers, DMA/token APIs, mac80211 rate/radiotap integration, coredump queueing, and common PM/reset helpers.
- Integration role: core fast path for interpreting hardware RXDs/TXS, keeping per-station airtime/accounting coherent, and translating transport-specific completion events into mt76/mac80211 semantics.
- Risks: RX parser is descriptor-layout-sensitive and exits on many malformed conditions; airtime counter handling depends on WTBL clear-on-overflow behavior; coredump accumulation uses fixed maximum buffer and silently drops overflowed fragments.
- Study notes: read three clusters separately: WTBL/airtime polling, RX descriptor parsing, and TX free/status handling. Those are the main correctness-critical paths.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/main.c`
- Purpose: mac80211-facing core operations for MT7921: HE capability population, start/stop, interface/STA lifecycle, channel changes, PM/monitor toggles, key install, BA setup, ROC, scan, CSA, SAR, AP mode, and rfkill polling.
- Important symbols: `mt7921_ops`, `mt7921_init_he_caps()`, `__mt7921_start()`, `mt7921_add_interface()`, `mt7921_mac_sta_add/remove/event()`, `mt7921_config()`, `mt7921_set_key()`, ROC/scan/channel-switch helpers.
- Dependencies: heavy use of mac80211 callbacks, mt76 common helpers, MCU command functions from `mcu.c`, and device capability bits from `mt7921.h`.
- Integration role: main policy/control layer between mac80211 and firmware/hardware; most user-visible wireless behavior is routed through this file.
- Risks: many state transitions depend on work/timer ordering and `MT76_STATE_*` bits; 6 GHz power-type handling is VIF-count-sensitive; key deletion intentionally skips some reassociation cases, which is security-motivated but subtle.
- Study notes: `mt7921_ops` is the roadmap. For review, follow callbacks from interface add -> station add/assoc -> start -> channel/PM paths.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mcu.c`
- Purpose: MCU protocol implementation for MT7921, including response parsing, unsolicited event handling, firmware capability/CLC loading, channel/ROC/BSS/STA config, beacon offload, RSSI monitor, sniffer, EEPROM access, suspend helpers, and firmware boot.
- Important symbols: `mt7921_mcu_parse_response()`, `mt7921_mcu_rx_event()`, `mt7921_run_firmware()`, `mt7921_mcu_get_nic_capability()`, `mt7921_load_clc()`, `mt7921_mcu_set_chan_info()`, `mt7921_mcu_sta_update()`, `mt7921_mcu_uni_add_beacon_offload()`.
- Dependencies: mt76 MCU messaging core, firmware trailer/region formats, connac2 helpers, tracepoints, and many struct definitions from `mcu.h`/`mt7921.h`.
- Integration role: firmware control plane for almost every high-level feature: initialization, regulatory limits, scan/ROC, PM, logging, event ingestion, offloads, and capability discovery.
- Risks: protocol parsing is command-specific and layout-sensitive; CLC parsing walks firmware-embedded variable-length blobs and can fail hard on malformed sizes; unsolicited event classification depends on exact `eid/ext_eid/seq/option` handling.
- Study notes: divide it into four parts: response parsing, unsolicited events, firmware bootstrap/capability loading, and feature commands. The CLC path is especially important for regulatory behavior.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mcu.h`
- Purpose: MT7921-specific MCU event/request layouts and protocol constants not shared with generic connac headers.
- Important symbols: `struct mt7921_mcu_tx_done_event`, `struct mt7921_mcu_eeprom_info`, `struct mt7921_txpwr_req/event`, `struct mt7921_wf_rf_pin_ctrl_event`, `struct mt7921_clc_info_tlv`, and enums for ext events and testmode.
- Dependencies: shared `mt76_connac_mcu.h`, packed LE layout expectations, and structures consumed in `mcu.c`, `debugfs.c`, and testmode code.
- Integration role: protocol ABI definitions for firmware event parsing and request payload building.
- Risks: binary compatibility is implicit; bad sizes or field interpretations would corrupt event parsing rather than fail loudly.
- Study notes: use alongside `mcu.c`; every custom event parser there maps back to a struct here.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mt7921.h`
- Purpose: central MT7921 family header defining device constants, firmware/event enums, CLC and TX power data structures, ROC types, queue IDs, helper macros, and cross-file function prototypes.
- Important symbols: queue/ring sizes, EEPROM/token constants, `struct mt7921_txpwr`, `struct mt7921_clc`/`mt7921_clc_rule`, `enum mt7921_roc_req`, SDIO packet types, L1 remap helpers `mt7921_reg_map_l1()`/`mt7921_l1_rr/wr/rmw()`.
- Dependencies: shared `mt792x.h`, `regs.h`, and many external helpers/macros.
- Integration role: umbrella contract tying together transport, MCU, MAC, regulatory, and debugfs code in this subtree.
- Risks: several inline helpers directly mutate remap registers, so callers must understand serialization/ordering implications; many constants double as firmware ABI.
- Study notes: this is the best index for the subtree’s vocabulary before diving into implementation files.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci.c`
- Purpose: PCIe transport driver for MT7921/7922/7920/7902, covering device IDs, register remapping, DMA queue topology, probe/remove, suspend/resume, and integration with mt76 bus ops.
- Important symbols: PCI ID table with firmware selection in `driver_data`, `__mt7921_reg_addr()` fixed-map/remap logic, `mt7921_dma_init()`, `mt7921_pci_probe()`, PM ops, and `mt7921_disable_aspm` module parameter.
- Dependencies: PCI core, mt76 MMIO/DMA helpers, chip-specific helpers from `pci_mac.c`/`pci_mcu.c`, and register macros from `regs.h`.
- Integration role: owns the MMIO transport abstraction and queue layout, then hands off to common MT7921 core registration.
- Risks: address mapping is hand-maintained and silently unsupported addresses return `0` after logging; MT7902 has several special cases in queue and IRQ layout; suspend/resume sequencing is long and failure-prone.
- Study notes: `__mt7921_reg_addr()` explains why higher layers can use physical-style addresses while bus ops hit remapped MMIO windows.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci_mac.c`
- Purpose: PCIe-specific TXWI preparation and full MAC reset recovery path.
- Important symbols: `mt7921e_tx_prepare_skb()` allocates DMA tokens and writes TX descriptors/txp; `mt7921e_mac_reset()` performs queue/IRQ/NAPI reset, firmware reload, EEPROM reload, MAC init, and PHY restart.
- Dependencies: connac2 TX descriptor helpers, token APIs, PCI DMA queues, and common start/firmware functions.
- Integration role: transport-specific counterpart to common datapath/reset code, used by `pci.c` driver ops and recovery paths.
- Risks: reset path is complex and partially reorders worker/NAPI enablement around firmware reload; TX preparation nulls `tx_info->skb` after descriptor ownership transfer, so cleanup relies on downstream completion.
- Study notes: compare this reset path with generic `mac_reset_work` to see which steps belong to bus recovery versus core reinitialization.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci_mcu.c`
- Purpose: PCIe MCU transport implementation: driver-own handshake, MCU message enqueue, and MCU ops registration/firmware init.
- Important symbols: `mt7921e_driver_own()`, `mt7921_mcu_send_message()`, `mt7921e_mcu_init()`.
- Dependencies: L1 remap helpers, mt76 connac2 MCU framing, PCI MCU queues (`WM`, `FWDL`), and `mt7921_mcu_parse_response()`.
- Integration role: thin transport bridge between common MCU protocol logic and PCIe TX rings.
- Risks: driver-own timeout is a hard failure gate; queue selection for `FW_SCATTER` is command-specific; firmware-download queue cleanup is mandatory after init.
- Study notes: this file is small but critical: it defines how all higher-level MCU requests physically reach firmware on PCIe.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/regs.h`
- Purpose: MT7921-specific register definitions layered on top of shared `mt792x_regs.h`.
- Important symbols: MDP registers, WFDMA interrupt enables/masks, ring bases, HIF remap register, WFSYS reset, and WTBL update registers.
- Dependencies: includes `../mt792x_regs.h`; consumed across init, MAC, PCI, and PM code.
- Integration role: local register ABI for MT7921-family code, especially DMA/interrupt handling and WTBL operations.
- Risks: this file intentionally exposes only a subset of the full address space; correctness depends on PCI remap logic in `pci.c` for many of these addresses.
- Study notes: pair this with `pci.c` address mapping and `init.c`/`mac.c` call sites to distinguish raw register semantics from transport remapping.

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio.c`
- Purpose: SDIO transport driver for MT7921/7902, handling probe/remove, interrupt parsing, worker integration, queue allocation, and SDIO suspend/resume.
- Important symbols: SDIO ID table, `mt7921s_txrx_worker()`, `mt7921s_parse_intr()`, `mt7921s_probe()`, `mt7921s_suspend()/resume()`.
- Dependencies: MMC/SDIO core, mt76 SDIO framework, common MT7921 ops, and SDIO-specific MCU/PM/reset helpers referenced through `hif_ops`.
- Integration role: provides the non-MMIO transport backend that still reuses the common MT7921 mac80211/MCU core.
- Risks: suspend waits for TX queues to empty and assumes SDIO bus idleness; interrupt parser trusts fixed on-wire layout sizes and validates only count bounds; PM references must balance around the custom `txrx_worker`.
- Study notes: compare with `pci.c` to see the transport abstraction boundary: common core is reused, but queue setup, interrupt ingestion, and PM behavior differ substantially.

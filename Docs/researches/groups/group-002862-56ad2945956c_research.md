## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/core.c`
- Purpose: central mac80211-facing glue for rtlwifi. It defines `rtl_ops`, firmware load callbacks, interface lifecycle, tx path entry, channel/config updates, key setup, WoWLAN suspend/resume, TSF helpers, AMPDU hooks, scan notifications, and assorted shared helpers exported to chipset-specific code.
- Important symbols/configuration: exported channel tables `channel5g` / `channel5g_80m`; delay helpers `rtl_addr_delay()` and `rtl_rfreg_delay()`; firmware path via `rtl_fw_do_work()` with optional `cfg->alt_fw_name`; mac80211 ops such as `rtl_op_start/stop/tx/config/set_key/bss_info_changed`; power-sequence interpreter `rtl_hal_pwrseqcmdparsing()`; descriptor-path helper `rtl_cmd_send_packet()`; DIG init `rtl_dm_diginit()`.
- Dependencies: heavy use of `struct rtl_priv` submodules from `wifi.h` (`rtlhal`, `mac80211`, `psc`, locks, cfg ops, intf ops), Linux firmware API, cfg80211/mac80211, CAM/security helpers, power-save helpers, and BT coexist callbacks.
- Integration role: this is the shared core every bus/chip backend plugs into. Chip-specific `cfg->ops` and bus-specific `intf_ops` provide the hardware actions, while this file handles policy and mac80211 state translation.
- Risks: dense shared-state mutation under mixed mutex/spinlock/workqueue/tasklet contexts; many hardware behaviors depend on magic constants and per-chip `cfg->ops`; key handling mixes HW/SW crypto fallback and can diverge by mode; WoWLAN pattern translation is easy to break because it rewrites OS Ethernet masks into HW 802.11 matching format.
- Study notes: trace `rtl_ops` first, then follow `cfg->ops` and `intf_ops` indirections; `rtl_op_bss_info_changed()` is the main link-state convergence point; channel width handling in `rtl_op_config()` is where 20/40/80 MHz state becomes hardware settings.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/core.h`
- Purpose: public header for the shared core layer.
- Important symbols/configuration: `RTL_SUPPORTED_FILTERS`; DIG thresholds (`DM_DIG_*`, `DM_FALSEALARM_*`); enums for CCK packet-detection stages and DIG connect/ext-port state; declarations for exported helpers and `rtl_ops`.
- Dependencies: relies on `struct ieee80211_ops`, `struct ieee80211_hw`, firmware callback types, and workqueue types from included kernel headers via transitive includes.
- Integration role: small ABI surface between generic rtlwifi code and chip/bus modules.
- Risks: threshold macros are global defaults, so chip-specific code may silently depend on them without local documentation.
- Study notes: read alongside `rtl_dm_diginit()` in `core.c` and any chipset DM code that consumes these constants.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/debug.c`
- Purpose: optional debug implementation behind `CONFIG_RTLWIFI_DEBUG`, covering log printers and a debugfs tree for register/CAM/BT coexist inspection and direct writes.
- Important symbols/configuration: `_rtl_dbg_print()`, `_rtl_dbg_print_data()`, `rtl_debug_add_one()/remove_one()`, top-level debugfs directory management, and writable debugfs nodes `write_reg`, `write_h2c`, `write_rfreg`.
- Dependencies: debugfs, seq_file, module params, register access helpers (`rtl_read_*`, `rtl_write_*`, `rtl_get_bbreg`, `rtl_get_rfreg`), CAM map indices, and BT coexist hooks.
- Integration role: diagnostic surface for live hardware state across MAC/BB/RF/CAM pages and firmware H2C injection.
- Risks: writable debugfs nodes can directly poke registers/RF/firmware commands with minimal validation; CAM dump polling loop reuses a decrementing counter and depends on hardware clearing bits promptly.
- Study notes: the `rtl_debugfs_priv` wrapper is the key pattern; page-series macros generate many nearly identical debugfs files from one callback.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/debug.h`
- Purpose: debug constants and conditional logging/debugfs API.
- Important symbols/configuration: log levels `DBG_WARNING`..`DBG_TRACE`; component bitmasks `COMP_*`; print/debug module masks; `rtl_dbg`, `RTPRINT`, `RT_PRINT_DATA` macros with no-op inline fallbacks when debug is disabled.
- Dependencies: `BIT()`/`BIT_ULL()` macros and `CONFIG_RTLWIFI_DEBUG`.
- Integration role: common tracing vocabulary used throughout rtlwifi.
- Risks: component-bit reuse (`COMP_EASY_CONCURRENT` aliases `COMP_USB`) means logs are intentionally multiplexed.
- Study notes: most runtime filtering is driven by `rtlpriv->cfg->mod_params->debug_mask` and `debug_level`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/efuse.c`
- Purpose: efuse/eeprom shadow-map handling, programming/readback state machines, hardware info extraction, and firmware block/page write helpers.
- Important symbols/configuration: `efuse_ops`; low-level byte accessors (`efuse_read_1byte`, `efuse_write_1byte`, `efuse_one_byte_read/write`); shadow APIs (`efuse_shadow_read/write/update`); packetized programming helpers (`efuse_pg_packet_read/write`, `enable_efuse_data_write`); power gating `efuse_power_switch()`; `rtl_get_hwinfo()`; firmware transfer helpers `rtl_fw_block_write()`, `rtl_fw_page_write()`, `rtl_fill_dummy()`.
- Dependencies: per-chip register map indices from `rtlpriv->cfg->maps`, `rtl_efuse` state, PCI-only hardware info path in `rtl_get_hwinfo()`, exported IO helpers, and debug macros.
- Integration role: converts physical efuse contents into the driver’s shadow maps and canonical hardware identity/config, then exposes generic read/write ops to the rest of rtlwifi.
- Risks: programming flow is complex and highly stateful; many loops poll hardware with fixed retry counts; `efuse_pg_packet_write()` uses a `static int repeat_times`, so retries persist across calls unless reset elsewhere; firmware writes depend on bus type and fixed `START_ADDRESS`.
- Study notes: distinguish three layers: raw efuse byte I/O, logical packetized map parsing/programming, and higher-level shadow-map/hwinfo use. `rtl_get_hwinfo()` is the consumer most other code cares about.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/efuse.h`
- Purpose: efuse constants, small data structures, and public function declarations.
- Important symbols/configuration: map selectors `EFUSE_INIT_MAP` / `EFUSE_MODIFY_MAP`; packet state flags `PG_STATE_*`; retry threshold `EFUSE_REPEAT_THRESHOLD_`; `struct pgpkt_struct`; `enum efuse_data_item`; firmware write helper declarations.
- Dependencies: `struct ieee80211_hw`, `struct rtl_priv`, and shared voltage definitions used by efuse power control.
- Integration role: shared interface for chip code that reads hardware configuration or uses firmware download helpers.
- Risks: state flags are bitmasks reused in custom state machines, so call-path assumptions matter.
- Study notes: pair with `efuse.c`; most ABI-relevant items are the shadow-map APIs and `rtl_get_hwinfo()`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pci.c`
- Purpose: PCI transport implementation for rtlwifi, including probe/remove, DMA ring setup, IRQ handling, ASPM policy, TX/RX descriptor processing, and bus-specific start/stop hooks.
- Important symbols/configuration: `rtl_pci_probe()/disconnect()/suspend()/resume()`; `rtl_pci_ops`; queue mapping via `_rtl_mac_to_hwqueue()`; TRX ring alloc/free/reset helpers; main IRQ handler `_rtl_pci_interrupt()`; RX path `_rtl_pci_rx_interrupt()`; TX completion `_rtl_pci_tx_isr()`; ASPM helpers `rtl_pci_enable_aspm()/disable_aspm()`.
- Dependencies: Linux PCI/MSI/DMA APIs, mac80211 allocation/registration, `rtl_ops` from core, chip `cfg->ops` for descriptor semantics and hardware init, BT coexist, rfkill, efuse init, and work/tasklet infrastructure.
- Integration role: concrete `intf_ops` backend for all PCIe Realtek variants in this tree. It owns resource lifetime, DMA descriptor ABI, interrupt mode, and bus-specific power quirks.
- Risks: highly concurrency-sensitive mix of IRQ, tasklet, workqueue, and mac80211 callbacks; old vs “new trx flow” doubles many code paths; queue/resource exhaustion paths return skb length rather than a standard errno; hardware quirks are encoded with raw config-space writes and subsystem-ID exceptions.
- Study notes: start from `rtl_pci_probe()` and `rtl_pci_ops`; then inspect ring layout in `pci.h`; finally read `_rtl_pci_interrupt()` together with chip-specific descriptor ops to understand actual packet movement.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pci.h`
- Purpose: PCI transport constants, ring/descriptor structs, device IDs, and MMIO helper inlines.
- Important symbols/configuration: queue IDs (`BK_QUEUE`..`HCCA_QUEUE`), ring sizes (`RT_TXDESC_NUM`, `RTL_PCI_MAX_RX_COUNT`, etc.), device-ID macros, `struct rtl_tx_desc` / `rtl_rx_desc` / buffer-desc types, ring structs, `struct rtl_pci`, `struct rtl_pci_priv`, `rtl_pcipriv()` / `rtl_pcidev()` accessors, MMIO helpers `pci_read*_sync` and `pci_write*_async`.
- Dependencies: Linux PCI headers, shared rtlwifi structs (`bt_coexist_info`, `rtl_led_ctl`, `acm_method`), and compile-time descriptor segment constants.
- Integration role: stable shared transport layout consumed by both generic PCI code and per-chip descriptor operations.
- Risks: descriptor format is opaque `u32 dword[]` storage, so correctness depends entirely on matching chip-specific accessors; duplicated device IDs reflect ambiguous hardware detection paths.
- Study notes: queue numbering differs from mac80211 AC numbering; compare with `_rtl_get_hal_qnum()` in `core.c` and `_rtl_mac_to_hwqueue()` in `pci.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/ps.c`
- Purpose: power-save control across IPS, LPS, software RF sleep, firmware LPS, and P2P notice-of-absence/offload handling.
- Important symbols/configuration: NIC on/off helpers `rtl_ps_enable_nic()` / `rtl_ps_disable_nic()`; RF state transition gate `rtl_ps_set_rf_state()`; IPS entry/exit `rtl_ips_nic_off/on()` and worker; LPS control `rtl_lps_enter/leave/set_psmode()`; software LPS beacon parsing and wake/sleep work; P2P power-save parsers `rtl_p2p_noa_ie()`, `rtl_p2p_action_ie()`, and command sender `rtl_p2p_ps_cmd()`.
- Dependencies: `rtl_priv` power-save state (`rtl_ps_ctl`), cfg ops for firmware/HW register programming, PCI `intf_ops` for ASPM toggling, mac80211 beacon/TIM parsing helpers, and BT coexist notifications.
- Integration role: centralized policy engine deciding when the radio can power down, when firmware should enter PS, and how P2P beacons/actions change that policy.
- Risks: many early returns based on dynamic state make behavior mode-dependent and timing-sensitive; RF transitions are serialized with manual spinlock polling; P2P IE parsing walks raw management-frame bytes and assumes layout correctness.
- Study notes: separate three concepts while reading: IPS = idle radio off, FW LPS = firmware-managed doze while linked, SW LPS = driver-managed RF sleep between beacons.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/ps.h`
- Purpose: public declarations for rtlwifi power-save helpers.
- Important symbols/configuration: `MAX_SW_LPS_SLEEP_INTV` and prototypes for IPS/LPS/SW-LPS/P2P PS entry points and work callbacks.
- Dependencies: workqueue types and `struct ieee80211_hw`.
- Integration role: common header used by core, PCI transport, and chip code that needs to trigger or react to power-state changes.
- Risks: header exposes many entry points, but sequencing rules live in `ps.c`, not here.
- Study notes: use this as a map of the PS subsystem surface area before reading the implementation.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pwrseqcmd.h`
- Purpose: compact DSL definition for hardware power-sequence command tables.
- Important symbols/configuration: command enums `PWR_CMD_*`; base-address and interface/fab/cut masks; `enum pwrseq_delay_unit`; packed `struct wlan_pwr_cfg`; field-extraction macros `GET_PWR_CFG_*`; parser declaration `rtl_hal_pwrseqcmdparsing()`.
- Dependencies: `wifi.h` for shared types and `struct rtl_priv`.
- Integration role: shared ABI between chip-specific power-sequence tables and the generic interpreter in `core.c`.
- Risks: bitfield-heavy layout plus mask matching makes correctness table-driven and hard to validate by inspection.
- Study notes: the header is only half the story; `rtl_hal_pwrseqcmdparsing()` shows how these table entries are executed.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rc.c`
- Purpose: rtlwifi’s mac80211 rate-control module, mostly selecting optimistic top rates and triggering AMPDU aggregation.
- Important symbols/configuration: `_rtl_rc_get_highest_rix()` computes a single top rate from mode/band/NSS/VHT bandwidth; `_rtl_rc_rate_set_series()` fills `ieee80211_tx_rate`; `rtl_get_rate()` populates up to four retry stages; `_rtl_tx_aggr_check()` and `rtl_tx_status()` decide when to start BA sessions; `rtl_rate_ops` registers as `"rtl_rc"`.
- Dependencies: mac80211 rate-control API, `rtl_sta_info` wireless-mode state from association/STA-add paths, RF type from PHY, and special-data detection from base/core code.
- Integration role: supplies a lightweight driver-local RC backend rather than relying on a more advanced external algorithm.
- Risks: logic is intentionally simplistic and firmware-centric; comments state the chosen rate is often informational rather than the real hardware rate; aggregation start depends on traffic heuristics and may be fragile around scanning/link transitions.
- Study notes: the important coupling is with `sta_entry->wireless_mode`, which is populated elsewhere (`core.c`).

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rc.h`
- Purpose: small header for the rtlwifi rate-control module.
- Important symbols/configuration: max rate indices for B/G/A/N/AC modes, `struct rtl_rate_priv`, and register/unregister prototypes.
- Dependencies: none beyond shared kernel types in consumers.
- Integration role: minimal public surface for module init/teardown and shared constants used by `rc.c`.
- Risks: indices are hard-coded to mac80211 numbering assumptions.
- Study notes: this header is mostly lookup constants; the real behavior is all in `rc.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/regd.c`
- Purpose: rtlwifi regulatory-domain setup and notifier handling.
- Important symbols/configuration: static country-code map `all_countries`; custom regdomain definitions (`rtl_regdom_*`); helpers applying beaconing, active-scan, and radar flags; channel-plan translation `channel_plan_to_country_code()`; init entry `rtl_regd_init()`; notifier `rtl_reg_notifier()`.
- Dependencies: cfg80211 regulatory API, wiphy bands/channels, efuse-derived `channel_plan`, and `rtl_regulatory` state in `rtl_priv`.
- Integration role: converts EEPROM channel plan into an initial custom world/regional regulatory domain, then adjusts channel flags as cfg80211 country information arrives.
- Risks: custom rules are coarse and static; active-scan and IBSS flags are reopened conditionally, so behavior depends on notifier initiator and existing beacon/country-IE state.
- Study notes: read `rtl_regd_init()` first, then `_rtl_reg_notifier_apply()` to see what changes later versus at driver init.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/regd.h`
- Purpose: regulatory header with country-code enums and init/notifier declarations.
- Important symbols/configuration: compatibility aliases redefining `IEEE80211_CHAN_NO_IBSS` and `IEEE80211_CHAN_PASSIVE_SCAN` to `IEEE80211_CHAN_NO_IR`; `struct country_code_to_enum_rd`; `enum country_code_type_t`.
- Dependencies: cfg80211/mac80211 channel flag definitions.
- Integration role: shared contract between the regulatory implementation and the rest of rtlwifi.
- Risks: the compatibility macro remapping hides semantic differences across kernel versions.
- Study notes: useful mainly for interpreting `regd.c` tables and country-code values.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/Makefile`
- Purpose: Kbuild fragment for the `rtl8188ee` chip-specific module.
- Important symbols/configuration: object list `rtl8188ee-objs := dm.o fw.o hw.o led.o phy.o pwrseq.o rf.o sw.o table.o trx.o`; module gate `obj-$(CONFIG_RTL8188EE) += rtl8188ee.o`.
- Dependencies: Kbuild and the `CONFIG_RTL8188EE` symbol.
- Integration role: defines the translation units composing the 8188EE hardware backend that plugs into the shared rtlwifi core.
- Risks: none in logic, but object ordering can matter if there are init-time symbol dependencies.
- Study notes: this file is the quickest inventory of 8188EE-specific implementation slices.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/def.h`
- Purpose: 8188EE/92C-family chip-definition header with bit encodings, descriptor queue selectors, and a few small data structs.
- Important symbols/configuration: chip-version masks and getters (`GET_CVID_*`, `IS_*` macros); queue selectors `enum rtl_desc_qsel`; hardware rate enum `rtl_desc92c_rate`; loopback/RF/power/interface enums; `struct phy_sts_cck_8192s_t` and `struct h2c_cmd_8192c`.
- Dependencies: `BIT()` macros and descriptor/rate conventions used by chip-specific TX/RX/firmware code.
- Integration role: local ABI/header for 8188EE-specific implementation files, especially descriptor construction and chip identification.
- Risks: macros encode hardware-version interpretation very compactly, so misuse can silently classify chips or RF chains incorrectly.
- Study notes: pair this with 8188EE `trx`/`hw` code when following descriptor fields or firmware H2C formats.

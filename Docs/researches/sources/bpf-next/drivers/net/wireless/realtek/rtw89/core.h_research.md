# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/core.h

Source group: `group-002891-206d40ec31c7`
Grouped report: `Docs/researches/groups/group-002891-206d40ec31c7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/core.h`
This is the umbrella interface/header for the `rtw89` driver core. It defines the driver’s shared vocabulary: chip families, bus types, PHY/MAC/RF capabilities, descriptor layouts, firmware/coexistence report formats, regulatory/power tables, runtime state objects, helper inlines, and the exported core API. In practice, most other `rtw89` source files will depend on this header’s enums, structs, and callback tables.

Important symbols and configuration:
- `struct rtw89_dev` is the top-level runtime object. It aggregates hardware state (`hal`, `mac`, `fw`, `hci`), calibration/state machines (`iqk`, `dpk`, `dack`, `cfo_tracking`, `tas`, `sar`, `regulatory`), coexistence (`btc`), scan/ROC/MCC/MLO state, CAM tables, worker items, and mac80211-facing objects.
- `struct rtw89_chip_info`, `struct rtw89_chip_ops`, and `struct rtw89_hci_ops` are the main hardware abstraction points. They separate generic core logic from chip-specific RF/BB/MAC behavior and bus-specific TX/RX/register access.
- TX/RX ABI-like layouts are explicit and versioned: `rtw89_txwd_body{,_v1,_v2}`, `rtw89_rxdesc_short/long{,_v2,_v3}`, `rtw89_tx_desc_info`, `rtw89_rx_desc_info`. These packed, little-endian structs are critical for firmware/HCI interoperability.
- Firmware and coexistence versioning is a major theme. `struct rtw89_fw_info`, `struct rtw89_fw_suit`, `enum rtw89_fw_feature`, `struct rtw89_btc_ver`, and many `*_v1/_v2/_v7/_v8` BTC report structs show that driver behavior is gated by firmware format/version.
- Link-aware MLO support is built into the data model: `rtw89_vif`/`rtw89_vif_link`, `rtw89_sta`/`rtw89_sta_link`, `assoc_link_on_macid[]`, MLO/DBCC enums, and helpers like `rtw89_vif_rcu_dereference_link()` and `rtw89_sta_rcu_dereference_link()`.
- Regulatory/power handling is rich and table-driven: `rtw89_regulation_type`, SAR/ACPI SAR structs, `rtw89_txpwr_*` tables, `rtw89_rfe_parms`, `rtw89_regulatory_info`, and `rtw89_chip_info` capability flags.

Dependencies and integration role:
- Depends heavily on Linux wireless stack types: `mac80211`/`cfg80211` (`ieee80211_vif`, `ieee80211_sta`, `ieee80211_ops`, `cfg80211_chan_def`, WOWLAN/sched-scan types).
- Uses kernel concurrency/lifetime primitives throughout: RCU, `completion`, `spinlock_t`, `atomic_t`, `work_struct`, `wiphy_work`, delayed work, linked lists, bitmaps, EWMA helpers, and SKB APIs.
- Integrates with firmware loading (`linux/firmware.h`), PCI-specific hooks (`pci_dev` in HCI clear path), DMI quirks, and low-level register/RF accessors.
- Serves as the contract between generic core code and per-chip/per-bus implementation files; the prototypes at the end are the core entry points for init/start/stop, TX/RX, scan, channel switching, BA/CAM management, regulatory setup, BTC notifications, and MLO/MCC operations.

Risks and sharp edges:
- Many comments explicitly warn about layout stability or ordering, e.g. regulation enums must not be reordered, derived `rtw89_chan` fields must stay in sync with `rtw89_chan_create()`, and BTC/H2C/C2H structs must remain `n*4` bytes. This is a strong sign of firmware ABI fragility.
- Extensive use of `__packed`, `__le*`, masks, and versioned unions means silent breakage is possible if a field size/order changes without matching firmware updates.
- Concurrency is nontrivial: link objects are RCU-visible, TX wait objects are completion-driven and RCU-freed, and multiple workqueues/timers touch shared state. Helpers often assume lock/wiphy context (`lockdep_assert_wiphy`, `synchronize_rcu()`).
- The header is highly coupled and monolithic. Small semantic changes to common enums/structs can ripple across TX/RX, RFK, coexistence, regulatory, and MLO code.
- Register helper inlines (`rtw89_write32_mask`, RF accessors) assume proper alignment/context and can be dangerous if called from the wrong state or with invalid masks.

Study notes:
- Read this file top-down by subsystem, not linearly by every enum. A useful order is: `rtw89_dev` -> `rtw89_chip_info`/`chip_ops`/`hci_ops` -> `rtw89_vif(_link)` and `rtw89_sta(_link)` -> TX/RX descriptor structs -> firmware structs -> BTC structs.
- Treat suffixes like `_v1/_v2/_v7` as protocol generations, especially in BTC and descriptor/report structures.
- The inline wrappers near the end are important because they encode expected call patterns, optional callbacks, and lifetime rules better than raw struct definitions do.
- For bring-up/debug work, the most central “maps” are `rtw89_chip_info`, `rtw89_fw_info`, `rtw89_btc`, `rtw89_hal`, `rtw89_mac_info`, and the CAM-related structs.

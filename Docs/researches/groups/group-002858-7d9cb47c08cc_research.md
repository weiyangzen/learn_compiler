## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/regs.h`
- Purpose: master register map for `rtl8xxxu` USB Realtek chips, covering MAC/PHY/RF/power/USB/SIE/firmware/interrupt space plus RF6052 radio registers.
- Important symbols: dense `REG_*` address constants and matching bitfields like `REG_SYS_FUNC`, `REG_CR`, `REG_RCR`, `REG_MCU_FW_DL`, `REG_HIMR0/HISR0`, `REG_RESPONSE_RATE_SET`, `REG_BEACON_CTRL`, `REG_CAM_CMD`, USB interrupt bits, and RF6052 `MODE_AG_*`.
- Chip-specific configuration is heavily encoded here: many aliases share addresses across generations (`8723B`, `8192E/F`, `8710B`), and comments mark special access rules such as 8710B register offset remapping and indirect SYSON access.
- Dependencies: relies on kernel bit helpers like `BIT()` and `GENMASK()` from included Linux headers elsewhere; intended to be consumed by low-level MMIO/USB register helpers declared in `rtl8xxxu.h`.
- Integration role: this is the hardware contract for the rest of `rtl8xxxu`; firmware download, RX/TX DMA, beaconing, rate control, EFUSE access, RF programming, LED/GPIO, and coexistence logic all need these constants.
- Risks: same numeric address reused under different names depending on chip, comments note uncertain behavior (“presumably”, “seems to be”), and wrong chip selection would silently program the wrong hardware block.
- Study notes: read by register range rather than alphabetically: `0x0000-0x00ff` system/power, `0x0100-0x02ff` DMA/LLT, `0x0400-0x07ff` protocol/WMAC, `0x0800+` BB/RF, `0xfe00+` USB, then the RF6052 table at the end.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.h`
- Purpose: central ABI/header for the `rtl8xxxu` driver family. It defines chip IDs, RX/TX descriptor layouts, firmware headers, EFUSE layouts, per-device state, and the chip-ops vtable.
- Important symbols: `enum rtl8xxxu_rtl_chip`, `rtl8xxxu_rxdesc16/24`, `rtl8xxxu_txdesc32/40`, H2C/C2H enums and payload unions, `rtl8xxxu_priv`, `rtl8xxxu_fileops`, and the many EFUSE structs for different chips.
- Dependencies: directly includes Linux USB/mac80211 headers and uses kernel types, rate info, LED classdev, URBs, delayed work, bitmaps, and EWMA helpers.
- Integration role: all runtime code hangs off `struct rtl8xxxu_priv` plus `struct rtl8xxxu_fileops`; generic code calls per-chip callbacks for power-on, PHY init, channel config, RX parsing, TX descriptor fill, firmware messaging, and TX power programming.
- Hardware/ABI relevance: descriptor structs and EFUSE structs are layout-sensitive, often `__packed`, little-endian aware, and use bitfields; they encode the wire format exchanged with device DMA and firmware.
- Risks: bitfield structs are fragile across endianness/compiler assumptions, many unions overlay raw bytes with typed layouts, and per-chip EFUSE offsets are easy to misread because fields move between variants.
- Study notes: start with `rtl8xxxu_priv` and `rtl8xxxu_fileops` to understand control flow, then read RX/TX descriptors, then EFUSE structs, then the helper prototypes split into generic, gen1, and gen2 paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/Kconfig`
- Purpose: Kconfig entrypoint for the separate `rtlwifi` mac80211 driver family, exposing PCI/USB Realtek device selections and common subcomponents.
- Important configuration: `RTL_CARDS` gates the whole family; individual drivers (`RTL8192CE`, `RTL8723BE`, `RTL8821AE`, `RTL8192CU`, etc.) select shared layers like `RTLWIFI`, `RTLWIFI_PCI`, `RTLWIFI_USB`, `RTL8192C_COMMON`, `RTL8723_COMMON`, and `RTLBTCOEXIST`.
- Dependencies: top-level dependency is `MAC80211 && (PCI || USB)`. Individual drivers narrow to `depends on PCI` or `depends on USB`.
- Integration role: encodes which shared code is built and when coexistence/common-code subtrees are pulled in.
- Risks: configuration matrix is selective; Bluetooth coexistence only exists for some PCI-era chips here, and this file does not mention `rtl8xxxu`, so these are parallel Realtek driver stacks rather than one unified stack.
- Study notes: follow `select` chains to understand build composition; `RTLWIFI_DEBUG` defaults to `y`, which affects debug capability rather than functionality.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/Makefile`
- Purpose: build graph for the `rtlwifi` core and transport/chip subdirectories.
- Important symbols/configuration: `rtlwifi-objs` builds the common core from `base.o`, `cam.o`, `core.o`, `debug.o`, `efuse.o`, `ps.o`, `rc.o`, `regd.o`, `stats.o`; `rtl_pci` and `rtl_usb` wrap bus-specific code.
- Integration role: ties Kconfig selections to actual object/subdirectory inclusion, including common chip libraries and `btcoexist/`.
- Dependencies: driven entirely by `CONFIG_RTLWIFI*`, `CONFIG_RTL8192*`, `CONFIG_RTL8723*`, `CONFIG_RTLBTCOEXIST`, etc.
- Risks: composition is spread across many subdirs; understanding a built module requires combining Kconfig selects with these `obj-*` rules.
- Study notes: for control flow, treat `rtlwifi` as the common library and each chip subdir as the hardware specialization layer.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/base.c`
- Purpose: large shared runtime layer for `rtlwifi`, handling mac80211 capability setup, TX metadata preparation, AMPDU state, deferred work, watchdogs, C2H processing, scan bookkeeping, and several management-frame helpers.
- Important symbols: `_rtl_init_mac80211`, `_rtl_init_hw_ht_capab`, `_rtl_init_hw_vht_capab`, `rtl_init_core`, `rtl_get_tcb_desc`, `rtlwifi_rate_mapping`, `rtl_tx_report_handler`, `rtl_watchdog_wq_callback`, `rtl_c2hcmd_enqueue`, `rtl_send_smps_action`, `rtl_make_del_ba`, `rtl_recognize_peer`.
- Dependencies: uses `wifi.h`, `rc.h`, `efuse.h`, `cam.h`, `ps.h`, `regd.h`, `pci.h`, plus Linux/mac80211 networking types. It depends heavily on `rtlpriv->cfg->ops` and optional BT coexistence callbacks.
- Integration role: this is the shared policy/mechanics layer between mac80211 and chip-specific `rtlwifi` ops. It sets supported bands/caps, translates mac80211 rate/protection decisions into driver descriptors, and runs periodic maintenance via workqueues.
- Notable behavior: watchdog computes traffic/load windows, manages power-save entry/exit, triggers roaming on beacon loss, expires scan-list entries, and runs coexistence callbacks. TX report handling tracks special packets by software sequence numbers and uses C2H firmware events for ACK status.
- Risks: many hard-coded heuristics and timeouts (traffic thresholds, 3-second TX report timeout treated as ACK, 10-second roam loss), manual 802.11/IP/UDP frame parsing, and vendor recognition via OUIs/BSSID prefixes can misclassify peers.
- Study notes: read in this order: mac80211 init, `rtl_get_tcb_desc` TX path, AMPDU helpers, watchdog/C2H queueing, then the management/action-frame helpers and peer-recognition heuristics.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/base.h`
- Purpose: public header for the `rtlwifi` base layer, exporting shared constants, peer/vendor IDs, TX descriptor helper macros, and function prototypes implemented in `base.c`.
- Important symbols: `enum ap_peer`, TX sizing constants like `RTL_TX_HEADER_SIZE`, bit-rate constants for HT/VHT caps, `SET_TX_DESC_SPE_RPT`, `SET_TX_DESC_SW_DEFINE`, and the prototype surface for init, AMPDU, C2H, rate mapping, special-packet detection, SMPS, scan backup, and peer recognition.
- Dependencies: assumes `rtl_priv`, `rtl_tcb_desc`, `rtlwifi_tx_info`, `wireless_mode`, and mac80211 types from other rtlwifi headers.
- Integration role: this is the stable interface used by the rest of `rtlwifi` to call common logic and manipulate common TX descriptor fields.
- Risks: descriptor write macros directly patch little-endian words in raw descriptor memory, so misuse is easy and type safety is minimal.
- Study notes: pair this header with `base.c`; the exported prototypes cleanly outline what the common layer owns.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/Makefile`
- Purpose: build recipe for the `rtlwifi` Bluetooth coexistence submodule.
- Important configuration: `btcoexist-objs` aggregates chipset/antenna-specific coexistence algorithms (`halbtc8192e2ant`, `halbtc8723b1ant`, `halbtc8723b2ant`, `halbtc8821a1ant`, `halbtc8821a2ant`) plus shared `halbtcoutsrc` and `rtl_btc`.
- Integration role: compiled only when `CONFIG_RTLBTCOEXIST` is enabled by Kconfig-selected chip families.
- Risks: coexistence logic is split per chip and antenna topology, so the active implementation depends on both build config and runtime chip matching.
- Study notes: `halbtcoutsrc` is likely the common façade; the `*1ant/*2ant` files are the policy specializations.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbt_precomp.h`
- Purpose: umbrella precompiled-style header for `rtlwifi` Bluetooth coexistence code.
- Important symbols/configuration: pulls in core rtlwifi headers plus `halbtcoutsrc.h` and chip-specific coexistence headers; defines interface constants `RT_PCI_INTERFACE`, `RT_USB_INTERFACE`, `RT_SDIO_INTERFACE`, and hard-wires `DEV_BUS_TYPE` to `RT_PCI_INTERFACE`.
- Dependencies: depends on the broader `rtlwifi` internal headers (`wifi.h`, `efuse.h`, `base.h`, `regd.h`, `cam.h`, `ps.h`, `pci.h`) and the coexistence headers in the same subtree.
- Integration role: centralizes include ordering and common macros for coexistence sources compiled by `btcoexist/Makefile`.
- Risks: the hard-coded `DEV_BUS_TYPE RT_PCI_INTERFACE` suggests this coexistence stack is PCI-oriented despite generic interface constants; it also locally redefines `BIT0`..`BIT31` instead of using standard kernel bit macros, which can encourage duplication.
- Study notes: treat this as an include hub rather than logic; the real behavior lives in `halbtcoutsrc` and the per-chip coexistence sources.

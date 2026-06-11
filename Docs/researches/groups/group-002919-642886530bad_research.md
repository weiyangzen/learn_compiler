## `sources/bpf-next/drivers/net/wireless/virtual/mac80211_hwsim.c`
- Purpose: full software 802.11 radio simulator for `mac80211`, exposing fake radios, channels, rate tables, scanning/ROC, beaconing, MLO/NAN/PMSR, regulatory experiments, and optional userspace medium simulation through generic netlink or virtio.
- Important configuration: module params `radios`, `channels`, `paged_rx`, `rctbl`, `support_p2p_device`, `mlo`, `multi_radio`, and `regtest` drive topology and feature exposure. `enum hwsim_regtest` plus the `hwsim_world_regdom_custom_*` tables are the main regulatory-test knobs.
- Core state: `struct mac80211_hwsim_data` is the per-radio hub; it stores advertised bands/channels/rates, interface combination limits, scan/ROC work items, channel state, PS mode, stats, pending TX queue, per-link beacon timers, PMSR state, NAN state, and userspace transport metadata (`portid`, `wmediumd`, `netgroup`).
- Key helpers: per-object “magic” guards (`hwsim_*_magic`) validate `vif`, `sta`, and chanctx private memory; `get_hwsim_data_ref_from_addr()` resolves radios by MAC through a global `rhashtable`; `hwsim_get_chanwidth()` normalizes `nl80211` widths for sanity checks.
- TX/RX integration: `mac80211_hwsim_tx()` is the main driver TX hook. It selects link/channel, performs software encryption, mirrors traffic to the monitor device, and then either sends frames through userspace (`mac80211_hwsim_tx_frame_nl()` via netlink/virtio) or delivers them directly to peer radios (`mac80211_hwsim_tx_frame_no_nl()`). RX is fed back into mac80211 by `mac80211_hwsim_rx()`.
- Control-plane integration: the file registers a generic-netlink family `MAC80211_HWSIM`, a per-net namespace state block (`struct hwsim_net`), a platform driver, debugfs knobs, a global monitor netdev, and optionally a virtio transport. Radio create/delete/get operations are exposed to userspace and multicast config changes.
- Feature exposure: three `ieee80211_ops` tables split behavior for simple radios, chanctx/multi-channel radios, and MLO radios. Capability tables advertise HT/VHT/HE/EHT/UHR/S1G support across 2/5/6 GHz, plus NAN, PMSR, background radar, and multi-radio decomposition.
- Risks visible in this excerpt:
  - `hwsim_world_regdom_custom_04` sets `.n_reg_rules = 6` but lists 7 `REG_RULE()` entries, which looks like a declarative mismatch.
  - `mac80211_hwsim_tx_frame_nl()` serializes retry data from `info->status.rates[]` instead of the prepared control rates, which is suspicious for pre-TX reporting.
  - `mac80211_hwsim_send_pmsr_ftm_request_peer()` emits `NL80211_PMSR_FTM_REQ_ATTR_BURST_DURATION` twice.
  - The TODO at file top is real technical debt: RX filter handling is incomplete, and TSF/IBSS airtime simulation is intentionally inaccurate.
- Study notes: follow the lifecycle from `init_mac80211_hwsim()` to `mac80211_hwsim_new_radio()`, then trace one TX through `mac80211_hwsim_tx()` and one userspace round-trip through `HWSIM_CMD_FRAME`/`HWSIM_CMD_TX_INFO_FRAME`. That covers most of the module’s architecture.

## `sources/bpf-next/drivers/net/wireless/virtual/mac80211_hwsim.h`
- Purpose: shared ABI/header for `mac80211_hwsim` userspace/kernel communication, especially wmediumd-style netlink control and virtio frame transport.
- Important symbols: `enum hwsim_commands` defines the generic-netlink command set, `enum hwsim_attrs` defines attribute IDs, and `enum hwsim_tx_control_flags` plus `enum hwsim_tx_rate_flags` define per-frame and per-rate metadata.
- ABI-relevant structs: `struct hwsim_tx_rate` and `struct hwsim_tx_rate_flag` are `__packed`, so layout stability matters for userspace peers. `enum hwsim_rate_info_attributes` mirrors `struct rate_info`-style nested reporting for PMSR results.
- Dependencies/integration: this header is consumed by the driver implementation and any userspace peer that injects frames, reports TX status, or manages radios. The comments explicitly position it as a protocol contract, not just internal declarations.
- Risks: `#define HWSIM_CMD_MAX (_HWSIM_CMD_MAX - 1)` appears to reference `_HWSIM_CMD_MAX`, while the enum defines `__HWSIM_CMD_MAX`; that looks like a typo in an ABI-facing header, even if currently unused.
- Study notes: treat the comments as protocol documentation. The driver’s `hwsim_genl_policy`, `hwsim_ops`, and PMSR parsers are the implementation counterparts for these enums and packed payloads.

## `sources/bpf-next/drivers/net/wireless/virtual/virt_wifi.c`
- Purpose: lightweight fake `cfg80211` implementation that wraps a normal Ethernet lower device and makes it appear as a station-mode Wi-Fi interface.
- Important state: `common_wiphy` is global and shared by all `virt_wifi` links. `struct virt_wifi_wiphy_priv` holds scan state, and `struct virt_wifi_netdev_priv` holds per-interface connect state, requested SSID/BSSID, carrier state, and simple TX counters.
- Exposed wireless model: one 2.4 GHz channel and one 5 GHz channel are advertised, with fixed HT/VHT capabilities and a synthetic AP identified by `fake_router_bssid` and SSID `VirtWifi`. Scans always report that one AP through `virt_wifi_inform_bss()`.
- Driver flow: `virt_wifi_make_wiphy()` registers a station-only `wiphy`; `virt_wifi_newlink()` stacks a new upper device over a lower Ethernet device, installs an RX handler, allocates `ieee80211_ptr`, and registers the upper netdev. RX packets are redirected to the upper device only when “connected”.
- Async behavior: scan and connect are both simulated with `delayed_work`, using two-second completion latency. Completion paths call cfg80211 helpers (`cfg80211_scan_done`, `cfg80211_connect_result`, `cfg80211_disconnected`) rather than manipulating nl80211 directly.
- Integration role: this is an `rtnl_link_ops` provider with kind `virt_wifi`, plus a netdevice notifier that tears down virtual Wi-Fi devices if the lower device disappears.
- Risks visible here:
  - `virt_wifi_connect_complete()` unconditionally calls `netif_carrier_on()` even when connection failed, which can make link state misleading.
  - The AP model is intentionally unrealistic: fixed SSID/BSSID/channel set, no auth/RSN handling, and only station mode.
  - `virt_wifi_scan()` ignores requested channels/SSIDs and always reports the same 5 GHz BSS.
- Study notes: the cleanest reading order is `virt_wifi_newlink()` -> `virt_wifi_connect()`/`virt_wifi_connect_complete()` -> `virt_wifi_rx_handler()`. That shows how the file maps Ethernet traffic into a minimal cfg80211 station abstraction.

## `sources/bpf-next/drivers/net/wireless/zydas/Kconfig`
- Purpose: vendor-level Kconfig menu gate for ZyDAS wireless drivers.
- Important configuration: `config WLAN_VENDOR_ZYDAS` is a pure menu bool, defaulting to `y`, and does not itself build code.
- Dependencies/integration: when enabled, it includes `drivers/net/wireless/zydas/zd1211rw/Kconfig`, so this file is just a namespace/container for the actual device driver options.
- Risk: none in logic; the help text makes clear this is only configurator structure, not a direct kernel feature switch.
- Study notes: read this together with the sibling `Makefile`; both are top-level dispatch points into the `zd1211rw` subdirectory.

## `sources/bpf-next/drivers/net/wireless/zydas/Makefile`
- Purpose: top-level build hook for the ZyDAS subtree.
- Important configuration: `obj-$(CONFIG_ZD1211RW) += zd1211rw/` means the whole subdirectory only participates when the specific driver symbol is enabled.
- Dependencies/integration: ties the vendor menu to Kbuild recursion; there is no standalone object at this level.
- Risk: none apparent; this is standard Kbuild plumbing.
- Study notes: all substantive implementation/build composition lives in the subdirectory’s own `Kconfig` and `Makefile`.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/Kconfig`
- Purpose: configuration entry for the ZyDAS ZD1211/ZD1211B USB WLAN driver and its optional debug mode.
- Important configuration: `config ZD1211RW` is a `tristate`, depends on `USB && MAC80211`, and `select`s `FW_LOADER`, reflecting a mac80211-based USB driver with external firmware needs. `config ZD1211RW_DEBUG` is a dependent bool for extra logging.
- Dependencies/integration: enabling this symbol controls the `zd1211rw` objects in the subdirectory `Makefile`; the firmware note is runtime-relevant because the driver expects external blobs.
- Risks: firmware availability is not enforced by Kconfig beyond `FW_LOADER`; build can succeed while runtime remains unusable without the firmware package.
- Study notes: this file tells you the architectural placement immediately: USB transport, mac80211 integration, firmware-loaded hardware, optional debug instrumentation.

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/Makefile`
- Purpose: object composition for the `zd1211rw` driver.
- Important build symbols: `zd1211rw-objs` aggregates chip logic (`zd_chip.o`), mac80211-facing logic (`zd_mac.o`), RF frontend implementations (`zd_rf_*`), common RF code (`zd_rf.o`), and USB transport (`zd_usb.o`).
- Dependencies/integration: the module is built as a single composite object `zd1211rw.o` when `CONFIG_ZD1211RW` is enabled. `ccflags-$(CONFIG_ZD1211RW_DEBUG) := -DDEBUG` injects compile-time debug code across the whole driver.
- Risks: RF support is split across several per-chip objects, so hardware coverage and behavior depend on runtime selection logic elsewhere; this file only shows the breadth of supported RF frontends, not how safely they are chosen.
- Study notes: the object list is a quick architecture map: USB bus layer, MAC layer, chip core, and multiple RF backends.

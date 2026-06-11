## `sources/bpf-next/include/net/cfg80211.h`

This chunk is a public cfg80211 wireless-driver API surface: mostly declarations, inline wrappers, data structs, and notification helpers used by drivers to interact with cfg80211/nl80211, regulatory logic, scan/BSS state, MLME events, vendor/testmode netlink messaging, RFkill, NAN, MLO, S1G, and data-path conversion.

Important symbols/configuration:
- Frequency/channel helpers: `ieee80211_channel_to_khz()`, `ieee80211_channel_to_freq_khz()`, `ieee80211_get_channel_khz()`, `ieee80211_chandef_to_khz()`, S1G start/end/sibling helpers. Many inline wrappers convert MHz to KHz.
- Radiotap parser API: `struct ieee80211_radiotap_iterator`, namespace structs, `ieee80211_radiotap_iterator_init()`, `ieee80211_radiotap_iterator_next()`.
- Data-path helpers: 802.11 to 802.3 conversion, A-MSDU validation/decoding, mesh header stripping, QoS classification.
- IE parsing utilities: `cfg80211_find_elem_match()`, `cfg80211_find_ie_match()`, vendor/extended IE finders, RNR iteration, element defragmentation/splitting/fragmentation.
- Regulatory APIs: `regulatory_hint()`, `regulatory_set_wiphy_regd{,_sync}()`, `freq_reg_info()`, beaconing checks, radar/CAC notifications, 6 GHz power-type mapping.
- Scan/BSS and MLME APIs: scan completion, scheduled scan notifications, BSS inform/get/ref/put/unlink/iterate, auth/assoc/connect/roam/disconnect notifications.
- MLO structs and notifications: per-link association response/connect/roam data, `cfg80211_links_removed()`, `cfg80211_mlo_reconf_add_done()`.
- Vendor/testmode netlink helpers: skb allocation/reply/event helpers, gated by `CONFIG_NL80211_TESTMODE`.
- Debug/logging helpers: `wiphy_*` printk wrappers, debugfs locked read/write gated by `CONFIG_CFG80211_DEBUGFS`.

Dependencies visible in the chunk include kernel networking and wireless types such as `struct wiphy`, `struct wireless_dev`, `struct net_device`, `struct sk_buff`, `struct ieee80211_channel`, `struct cfg80211_chan_def`, `struct cfg80211_bss`, nl80211 enums/commands/attrs, RFkill, debugfs/user pointers, endian types, allocation flags, and common kernel helpers/macros (`BIT`, `GENMASK_ULL`, `WARN_ON`, `ERR_PTR` conventions, `__must_check`, `__user`).

Integration role: this header is the contract drivers compile against. Drivers use it to report asynchronous hardware/firmware events to cfg80211, allocate nl80211 replies/events, query regulatory/channel constraints, convert frame formats, and keep userspace informed about scan, connection, roaming, channel switch, DFS/CAC, NAN, and MLO state. Several inline functions are compatibility/convenience adapters around richer KHz-based or struct-based APIs.

Risks and sharp edges:
- Unit mismatches are easy: the file has parallel MHz and KHz APIs, with inline wrappers doing `MHZ_TO_KHZ()`/`KHZ_TO_MHZ()`.
- Ownership/refcounting matters for BSS pointers; comments explicitly require `cfg80211_put_bss()` and note cases where ownership moves to cfg80211.
- Locking constraints are significant: some calls require the wdev mutex, RTNL, or wiphy mutex; some are asynchronous and need no locks.
- skb ownership varies: some helpers consume SKBs, some do not; vendor/testmode event/reply functions consume allocated SKBs.
- IE helpers only validate that elements fit in the provided buffer; callers remain responsible for semantic length/order assumptions.
- MLO APIs rely on valid link IDs, bitmasks, and per-link arrays sized by `IEEE80211_MLD_MAX_NUM_LINKS`; invalid masks or missing BSS entries can break state reporting.
- Conditional compilation changes API availability/behavior for testmode, cfg80211, debugfs, and verbose debug builds.

Study notes:
- Treat this as a driver-facing API index rather than implementation logic.
- Pay special attention to comments documenting context, ownership, and allocation flags; they are part of the operational contract.
- For ABI/binary-tooling work, structs in this header affect out-of-tree module builds, and inline helpers are compiled into callers.
- nl80211 command/attribute use appears throughout vendor/testmode and notification helpers, tying kernel driver events to userspace-visible netlink behavior.

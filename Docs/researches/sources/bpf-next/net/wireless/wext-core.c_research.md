# Research: sources/bpf-next/net/wireless/wext-core.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/wireless/wext-core.c`
- Purpose: central Wireless Extensions core for ioctl dispatch, event formatting, per-net netlink event queuing, and helper stream builders.
- Important symbols/config: `standard_ioctl[]` and `standard_event[]` define ABI metadata; `wireless_send_event()` builds `IFLA_WIRELESS` rtnetlink payloads, including a `CONFIG_COMPAT` 32-bit layout; `wext_handle_ioctl()`/`compat_wext_handle_ioctl()` are the user entry points; `get_wireless_stats()` and `get_handler()` select either legacy `dev->wireless_handlers` or cfg80211 wext shims.
- Dependencies/integration: uses rtnetlink, per-net state (`net->wext_nlevents`), workqueue flushing, `ioctl_private_call()` from `wext-priv.c`, and cfg80211 WEXT glue when `CONFIG_CFG80211_WEXT` is enabled.
- Risks/study notes: heavy ABI-compat code around `iw_point` and event padding is easy to break; `IW_DESCR_FLAG_RESTRICT` intentionally suppresses sensitive payloads in events; cfg80211 WEXT path warns once and refuses MLO/`WIPHY_FLAG_DISABLE_WEXT`, showing this is legacy compatibility, not a first-class Wi-Fi path.

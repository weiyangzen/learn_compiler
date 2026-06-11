# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/vendor_cmd.c

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/vendor_cmd.c`
- Purpose: registers TI-specific `nl80211` vendor commands/events and implements three SmartConfig command handlers.
- Important symbols/configuration:
  - Netlink attribute policy: `wlcore_vendor_attr_policy`.
  - Command handlers: `wlcore_vendor_cmd_smart_config_start()`, `_stop()`, `_set_group_key()`.
  - Registration tables: `wlcore_vendor_commands[]`, `wlcore_vendor_events[]`.
  - Entry point: `wlcore_set_vendor_commands()`.
- Dependencies:
  - Uses `wiphy_to_ieee80211_hw()` to reach `struct wl1271`.
  - Calls driver operations `wlcore_smart_config_start/stop/set_group_key()`; those are not defined here but are visible as integration points.
  - Uses `nla_parse_deprecated()`, `nla_get_u32()`, `nla_len()`, `nla_data()` for vendor payload handling.
  - Shares runtime-PM and `wl->mutex` pattern with the rest of the driver.
- Integration role:
  - Connects userspace vendor netlink requests to firmware SmartConfig functionality while ensuring device state is `WLCORE_STATE_ON` and runtime PM is active.
  - Exposes vendor events with TI OUI so user space can subscribe to SmartConfig sync/decode notifications.
- Risks:
  - Attribute validation is minimal: only presence/type/length via policy, no semantic checks on group IDs or key material beyond `WLAN_MAX_KEY_LEN`.
  - `wdev` is unused in all handlers; policy flags enforce netdev/running state externally, but no per-interface selection logic is visible here.
  - Uses deprecated netlink parsing API, which is common in kernel code but worth noting.
- Study notes:
  - This file is thin glue. Most behavior is in firmware op implementations and userspace contract defined by the enums in `vendor_cmd.h`.

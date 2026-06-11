# Research: sources/bpf-next/drivers/staging/rtl8723bs/os_dep/wifi_regd.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/wifi_regd.c`
- Purpose: custom regulatory-domain setup for the RTL8723BS cfg80211 device, with a world-like 2.4 GHz policy and driver-specific channel flag application.
- Important symbols/configuration: `rtw_regdom_rd`, `_rtw_reg_apply_flags()`, `_rtw_reg_notifier_apply()`, `_rtw_regdomain_select()`, `_rtw_regd_init_wiphy()`, `rtw_regd_init()`, `rtw_reg_notifier()`.
- Dependencies/integration: used from `rtw_wdev_alloc()` in `ioctl_cfg80211.c`; consumes `mlmeextpriv.channel_set` and `rtw_ieee80211_channel_to_frequency()` to translate the driver’s channel plan into cfg80211 `wiphy->bands[]` flags.
- Risks/study notes: regulatory behavior is mostly hard-coded and limited to 2.4 GHz channels 1-13 in the visible regdomain. Actual enable/disable state is then overwritten by channel-plan application, so driver state can dominate cfg80211 defaults.

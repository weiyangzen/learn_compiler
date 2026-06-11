# Research: sources/bpf-next/drivers/staging/rtl8723bs/os_dep/ioctl_cfg80211.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/ioctl_cfg80211.c`
- Purpose: cfg80211 glue layer for the RTL8723BS staging driver; maps Linux wireless operations into driver MLME/security/scan/AP/monitor-management flows and reports events back to cfg80211.
- Important symbols/configuration: static capability tables (`rtw_cipher_suites`, `rtw_rates`, `rtw_2ghz_channels`, `rtw_cfg80211_default_mgmt_stypes`), `rtw_spt_band_alloc()`, BSS helpers (`rtw_cfg80211_inform_bss`, `rtw_cfg80211_check_bss`), key paths (`cfg80211_rtw_add_key`, `rtw_cfg80211_set_encryption`, `rtw_cfg80211_ap_set_encryption`), connect/scan/AP ops, monitor netdev support, `rtw_cfg80211_ops`, `rtw_wdev_alloc/free/unregister`.
- Dependencies/integration: depends on cfg80211/nl80211/mac80211 types and many internal driver services from MLME, power, security, scan, TX, AP handling, and regulatory init (`rtw_regd_init`). `os_intfs.c` invokes `rtw_cfg80211_init_wiphy()`, `sdio_intf.c` invokes `rtw_wdev_alloc()`.
- Integration role: this is the user/kernel control-plane boundary for station/AP/IBSS/monitor behavior. It also translates driver scan/connect state into cfg80211 notifications and creates the `wiphy` object used by the rest of the stack.
- Risks: many stubs return success with no real implementation (`get_key`, `set_wiphy_params`, `stop_ap`, add/change station, txpower setters). Several paths build frame/IE offsets manually, so malformed lengths could cause subtle bugs. `cfg80211_rtw_mgmt_tx()` reports TX status optimistically before actual transmission. Power/scan denial and lock sequencing are easy regression points.
- Study notes: track three clusters first: scan/BSS reporting, security/key install, and virtual interface/monitor management. Those drive most externally visible behavior.

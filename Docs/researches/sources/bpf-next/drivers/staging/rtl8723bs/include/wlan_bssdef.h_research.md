# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/wlan_bssdef.h

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/wlan_bssdef.h`
- Purpose: central 802.11 data-model header for the RTL8723BS driver; defines SSID, PHY/BSS metadata, encryption/auth enums, and the packed `wlan_bssid_ex` scan/join record carried through cfg80211/MLME paths.
- Important symbols: `MAX_IE_SZ`, `struct ndis_802_11_ssid`, `struct ndis_802_11_conf`, `struct wlan_phy_info`, `struct wlan_bcn_info`, `struct wlan_bssid_ex`, `get_wlan_bssid_ex_sz()`, `struct wlan_network`, power/VCS/UAPSD-related enums/macros.
- Dependencies/integration: depends on kernel integer types plus `ETH_ALEN`, `list_head`; `ioctl_cfg80211.c` consumes `wlan_network`/`wlan_bssid_ex` heavily for scan, connect, IBSS, and BSS cache reporting.
- Risks/study notes: `wlan_bssid_ex` is `__packed` and carries variable-length IE payload via fixed tail buffer plus `ie_length`; callers must trust `ie_length` and size math. `get_wlan_bssid_ex_sz()` does no bounds check. Several legacy NDIS-style enums and duplicated aliases encode driver ABI assumptions.

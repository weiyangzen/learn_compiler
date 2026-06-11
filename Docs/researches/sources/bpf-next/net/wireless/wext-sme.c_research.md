# Research: sources/bpf-next/net/wireless/wext-sme.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/wireless/wext-sme.c`
- Purpose: cfg80211-managed-station WEXT compatibility layer for connect state, SSID/BSSID/channel settings, and a small MLME subset.
- Important symbols/config: `cfg80211_mgd_wext_connect()` assembles cached WEXT state into `cfg80211_connect()` arguments; `cfg80211_mgd_wext_siwfreq()`, `siwessid()`, `siwap()` update connect intent and disconnect/reconnect as needed; `cfg80211_wext_siwgenie()` manages custom IEs; `cfg80211_wext_siwmlme()` only supports deauth/disassoc.
- Dependencies/integration: tightly coupled to `struct wireless_dev::wext` fields, cfg80211 connect/disconnect APIs, and station mode (`NL80211_IFTYPE_STATION`) only.
- Risks/study notes: many operations reject `valid_links`/MLO-like state, matching the broader “WEXT is not for modern multi-link Wi-Fi” theme; reconnect side effects are immediate and stateful, so order of old WEXT ioctls matters.

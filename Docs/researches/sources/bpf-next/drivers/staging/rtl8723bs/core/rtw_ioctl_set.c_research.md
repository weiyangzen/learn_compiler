# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ioctl_set.c

Source group: `group-003343-b5f0e1985042`
Grouped report: `Docs/researches/groups/group-003343-b5f0e1985042_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ioctl_set.c`
Purpose: user/request-facing MLME setters for SSID/BSSID/infrastructure mode/authentication/keys/scan, plus a current-rate query helper. It translates high-level connect/disconnect/scan requests into MLME state changes and queued commands.

- Important symbols/configuration: `rtw_validate_bssid()` and `rtw_validate_ssid()` gate basic input validity. `rtw_do_join()` is the central “pick from scan queue or trigger scan/create IBSS” routine. `rtw_set_802_11_ssid()` and `rtw_set_802_11_connect()` update `assoc_ssid`/`assoc_bssid`, enforce TKIP countermeasure policy, and either defer join until survey completes or call `rtw_do_join()` immediately. `rtw_set_802_11_infrastructure_mode()` tears down old state and switches fw state bits. `rtw_set_802_11_add_wep()` fills software key state then issues `rtw_set_key()`. `rtw_get_cur_max_rate()` derives a current max PHY rate from HT MCS or legacy supported rates.
- Dependencies: MLME state/locks, scan queue selection helpers, command helpers from `rtw_cmd.c`, security state, cfg80211 indication functions, and station lookup/rate helpers.
- Integration role: this is the top of the core connect configuration path in this subset. It bridges external requests into MLME+command machinery.
- Risks: many routines expect precise lock state and mutable firmware state bits; ordering mistakes can cause duplicate disconnects or stale `to_join`. SSID validation only checks length, not content. `rtw_do_join()` behavior differs significantly depending on scan queue contents and adhoc/station mode, so reproducing bugs requires tracking both state flags and queue population.
- Study notes: read `rtw_do_join()` together with `rtw_select_and_join_from_scanned_queue()` in `rtw_mlme.c` and `rtw_joinbss_cmd()` in `rtw_cmd.c`; that is the main connection path.

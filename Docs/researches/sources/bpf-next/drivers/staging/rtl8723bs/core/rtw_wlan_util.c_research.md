# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_wlan_util.c

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_wlan_util.c`
- Purpose: mixed WLAN utility layer covering rate-set translation, operational channel/bandwidth bookkeeping, CAM entry management, WMM/HT/ERP association handling, beacon consistency checks, and assorted MLME-side helpers.
- Important symbols: rate helpers (`networktype_to_raid_ex()`, `ratetbl2rateset()`, `set_mcs_rate_by_mask()`), channel setters (`rtw_set_oper_ch/bw/choffset()`, `set_channel_bwmode()`), CAM helpers (`write_cam*()`, `rtw_camid_alloc/free/search()`), QoS/HT handlers (`WMM_param_handler()`, `WMMOnAssocRsp()`, `HT_caps_handler()`, `HTOnAssocRsp()`), beacon logic (`rtw_check_bcn_info()`, `update_beacon_info()`), and MAC ID helpers (`rtw_alloc_macid()`/`rtw_release_macid()`).
- Dependencies/config: tightly coupled to `mlmeextpriv`, `mlmepriv`, `registrypriv`, `dvobj_priv`, hardware register setters (`rtw_hal_set_hwreg()`, `rtw_hal_set_chan()`, `rtw_hal_set_chnl_bw()`), and IE parsers such as `rtw_get_ie()`, `rtw_parse_wpa_ie()`, `rtw_parse_wpa2_ie()`.
- Integration role: this is the policy glue between parsed 802.11 management data and device/hardware state. It feeds TX rate adaptation, CAM programming, QoS queues, HT capability negotiation, and link health monitoring.
- Risks: heavy dependence on raw IE parsing and magic offsets. `rtw_check_bcn_info()` is especially fragile: it reconstructs a temporary `wlan_bssid_ex`, compares many fields, and can force disconnect behavior after repeated mismatches. The SSID parsing path uses `p + 2` even when no SSID IE was found, which is unsafe. CAM allocation/search logic is lock-protected but strongly tied to `cam_cache` coherence.
- Study notes: follow `WMMOnAssocRsp()`, `HT_caps_handler()`, and `bwmode_update_check()` together; they explain how association response IEs propagate into queue parameters, bandwidth state, and per-station RA updates. The CAM helpers also connect directly to security key installation.

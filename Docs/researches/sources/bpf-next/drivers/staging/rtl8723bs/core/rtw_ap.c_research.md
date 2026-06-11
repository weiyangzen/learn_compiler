# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ap.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ap.c`
- Purpose: AP-mode control plane for RTL8723BS: AP startup/shutdown, beacon composition/update, station lifecycle, ACL management, security key programming, HT/WMM capability handling, and keep-alive/aging.
- Key symbols: `start_ap_mode()/stop_ap_mode()`, `start_bss_network()`, `rtw_check_beacon_data()`, `update_beacon()` and IE-specific helpers, `expire_timeout_chk()`, `update_sta_info_apmode()`, `bss_cap_update_on_sta_join()/leave()`, `ap_free_sta()`, ACL functions, key setters (`rtw_ap_set_pairwise_key`, `rtw_ap_set_group_key`, `rtw_ap_set_wep_key`).
- Dependencies/integration: deeply tied to driver-private MLME, STA, security, HAL, and command subsystems; AP startup eventually issues `rtw_startbss_cmd()`, programs hardware registers via `rtw_hal_set_hwreg()`, and updates per-station rate adaptation.
- Risks: state machine is broad and mutable, with many counters affecting beacon IEs and HT protection mode; several helpers modify beacon IE blobs in place with manual offset arithmetic; concurrency relies on assorted spinlocks and deferred command execution. The code also contains obvious placeholders/empty helpers (`update_bcn_fixed_ie`, HT/RSN/WPA/WMM/P2P beacon update stubs).
- Study notes: `expire_timeout_chk()` shows the AP keep-alive policy, including null-data probing and PS-station TIM manipulation; `rtw_check_beacon_data()` is the main parser that turns hostapd-supplied beacon IE data into internal BSS/security/HT state before starting the AP.

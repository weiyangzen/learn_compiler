# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_ioctl.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_ioctl.c`
- Purpose: STA-side control/IOCTL helpers for multicast filtering, BSS selection/association, host sleep, power/rate/tx-power settings, IE/key management, register/EEPROM access, remain-on-channel, and assorted firmware queries.
- Important symbols/configuration: `disconnect_on_suspend` module param; `mwifiex_bss_start()` is the main connect/join path; `mwifiex_set_hs_params()/mwifiex_enable_hs()/mwifiex_cancel_hs()` drive host-sleep; `mwifiex_set_tx_power()`, `mwifiex_drv_set_power()`, `mwifiex_drv_get_data_rate()` are core runtime controls; `mwifiex_set_gen_ie_helper()` multiplexes WPA/WAPI/WPS/generic IEs; `mwifiex_sec_ioctl_set_wep_key()/..._set_wpa_key()/..._set_wapi_key()` map cfg80211-style key requests to firmware commands.
- Dependencies: heavily centered on `mwifiex_send_cmd()` plus cfg80211 BSS/IE APIs, firmware blobs via `request_firmware()`, and shared driver state in `struct mwifiex_private/adapter`. Regulatory path ties `mwifiex_process_country_ie()` to `HostCmd_CMD_802_11D_DOMAIN_INFO` and power-table download.
- Integration role: this is the bridge from cfg80211/user-triggered operations into firmware HostCmd transactions and local driver state mutation before/after those transactions.
- Risks: `mwifiex_fill_new_bss_desc()` assumes `bss->ies` is present after RCU dereference; `mwifiex_set_wps_ie()` allocates a new buffer on every nonzero set without freeing an old one first; `mwifiex_sec_ioctl_set_wpa_key()` has `remove_key` permanently false despite the comment about disabling keys; several helpers return plain `-1` instead of specific errno; generic-IE packing silently drops exact-fit/full-buffer cases because of `<` rather than `<=`.
- Study notes: track how `curr_pkt_filter`, `sec_info`, `hs_cfg`, and `attempted_bss_desc` evolve around `mwifiex_send_cmd()`. The association path also couples regulatory IE parsing, band selection, and 11h closed-channel checks.

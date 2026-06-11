# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_wifi_regd.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_wifi_regd.h`
- Purpose/role: regulatory-domain integration hooks for cfg80211: `rtw_regd_init` and `rtw_reg_notifier`.
- Risks/study: tiny public surface, but correctness depends on cfg80211 regulatory callbacks and the channel-plan machinery elsewhere. Study alongside `rtw_mlme_ext.h` and EEPROM channel-plan fields.

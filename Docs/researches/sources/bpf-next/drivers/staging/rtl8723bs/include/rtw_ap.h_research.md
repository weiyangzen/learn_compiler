# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ap.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ap.h`
- Purpose/role: AP-mode control surface: beacon updates, STA admission/keying, ACL management, BSS start/restore, station bookkeeping, and AP mode start/stop.
- Risks/study: visible syntax/layout issue: the include guard closes before `void update_bmc_sta(struct adapter *padapter);`, leaving that declaration outside the guard and exposed to multiple inclusion effects. AP-mode changes should also be reviewed against `sta_info.h`, `rtw_mlme_ext.h`, and security helpers.

# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ioctl_set.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ioctl_set.h`
- Purpose/role: high-level set/connect ioctl helper prototypes for auth, WEP, disassociate, scan, infrastructure mode, SSID/BSSID connect, join, and current-rate query.
- Risks/study: small API surface, but it mediates user-requested state changes into MLME/security commands. Keep semantics aligned with `rtw_mlme.h` and `rtw_cmd.h`.

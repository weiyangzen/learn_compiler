# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/ioctl_cfg80211.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/ioctl_cfg80211.h`
- Purpose/role: cfg80211-facing adapter wrapper. `struct rtw_wdev_priv` stores `wireless_dev`, current scan request, monitor interface state, and power-management flags; exported helpers initialize/unregister the wiphy and report connect/disconnect/scan/action events to cfg80211.
- Risks/study: integration correctness depends on kernel cfg80211 API expectations and object lifetime of `scan_request`/monitor netdevs. Macros like `rtw_cfg80211_rx_mgmt` wrap kernel APIs directly, so kernel-version drift is the main maintenance pressure.

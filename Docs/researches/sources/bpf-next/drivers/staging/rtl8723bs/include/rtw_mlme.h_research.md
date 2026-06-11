# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_mlme.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_mlme.h`
- Purpose/role: core MLME state and event API. It defines firmware-state flags, scan/roam constants, `struct mlme_priv`, link-detect/scan control structures, hostapd integration, numerous event callbacks, scan/association timers, IE caches, roaming helpers, and security/HT update entry points.
- Risks/study: `mlme_priv` is highly shared state with explicit locking rules documented in comments; violating lock ordering can deadlock. Roaming, scan-deny, association buffers, and beacon/P2P/WPS IE ownership are the main study points before modifying lifecycle code.

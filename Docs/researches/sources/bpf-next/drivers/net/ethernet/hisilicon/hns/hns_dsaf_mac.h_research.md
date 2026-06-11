# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.h

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.h`
- Purpose: shared MAC-layer contract and state definitions.
- Important symbols/config: `enum mac_mode` encodes interface+speed; `struct mac_driver` is the backend callback table; `struct hns_mac_cb` is the main per-port state object; `struct mac_hw_stats` layout is used by offset-based stats export.
- Dependencies/integration: included by DSAF core, misc, and MAC backend code; exposes the interface between generic MAC logic and specific GMAC/XGMAC drivers.
- Risks/study notes: offset-based stats (`MAC_STATS_FIELD_OFF`) make field order ABI-sensitive for ethtool stats. `addr_entry_idx[]` tracks per-VF MAC programming state. Callback naming is a bit uneven (`set_pause_enable` vs `get_pause_enable`), so call sites need careful reading.

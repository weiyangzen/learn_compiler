# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/sta_info.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sta_info.h`
- Purpose/role: per-station and station-table state for AP/STA operation. Key types are `struct sta_info`, `struct sta_priv`, ACL structures, stats, RSSI tracking, per-STA xmit/recv state, HT/QoS/security capability fields, and allocation/lookup/free APIs.
- Risks/study: this is shared mutable state across data, MLME, security, and AP code. `NUM_STA` is only 32 here, so table sizing, MACID/AID mapping, and bitmap logic are fixed constraints that must stay consistent with firmware/HAL limits.

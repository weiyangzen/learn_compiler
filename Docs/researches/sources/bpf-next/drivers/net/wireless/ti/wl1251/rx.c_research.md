# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/rx.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/rx.c`
- Purpose: wl1251 receive path over firmware double-buffered RX rings.
- Important symbols/config: `wl1251_rx_header()` reads the current descriptor, `wl1251_rx_status()` converts firmware metadata to `ieee80211_rx_status`, `wl1251_rx_body()` copies packet payload out of device memory, and `wl1251_rx_ack()` notifies firmware via `INTR_TRIG_RX_PROC{0,1}`.
- Dependencies/integration: depends on `wl->data_path` addresses learned during init, rate/modulation constants from `reg.h`/`rx.h`, ACX TSF query for IBSS beacons, and mac80211 `ieee80211_rx_ni()`.
- Risks/study notes: rate mapping is manual and special-cases the ambiguous `0x0a` encoding for 1 vs 12 Mbps. Packet copy uses the descriptor-provided length and a hard-coded extra `+ 20` offset after the descriptor, which is firmware-layout knowledge worth verifying when auditing ABI changes.

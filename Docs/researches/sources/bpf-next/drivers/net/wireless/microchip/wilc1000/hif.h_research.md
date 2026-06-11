# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/hif.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/hif.h`
- Purpose: public HIF state/operation definitions.
- Important symbols: interface mode enums (`WILC_AP_MODE`, `WILC_STATION_MODE`, etc.), `enum host_if_state`, `struct host_if_drv`, `struct wilc_conn_info`, `struct wilc_remain_ch`, and exported HIF APIs.
- Integration role: shared by cfg80211/netdev/HIF core; defines timer-owned state and scan/connect callback contracts.
- Risks/study notes: `HOST_IF_EXTERNAL_AUTH` adds WPA3/SAE handshake staging; `host_if_drv` is the mutable per-interface firmware-control state object used nearly everywhere.

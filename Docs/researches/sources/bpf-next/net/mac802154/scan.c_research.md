# Research: sources/bpf-next/net/mac802154/scan.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/scan.c`
- Purpose: active/passive scan orchestration, beacon request transmission, beaconing, and association/disassociation management.
- Important symbols: `mac802154_trigger_scan_locked`, `mac802154_scan_worker`, `mac802154_process_beacon`, `mac802154_send_beacons_locked`, association/disassociation send/process helpers.
- Dependencies: driver ops for stop/start/channel set, MLME TX helpers, cfg802154 scan/beacon notifications, RCU-held scan/beacon request pointers.
- Integration role: drives channel hopping and asynchronous MLME management flows on the MAC workqueue.
- Risks: scan/beacon workers mix RTNL, RCU, delayed work, and device state checks; cleanup correctness is central because scan abort and completion come from different contexts.
- Study notes: active scan fabricates a broadcast beacon request frame; association response handling uses completions and local state (`assoc_done`, `assoc_status`, `assoc_addr`) for sync wait semantics.

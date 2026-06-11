# Research: sources/bpf-next/net/batman-adv/bat_v_elp.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_v_elp.c`
- Purpose: BATMAN_V Echo Location Protocol engine for neighbor liveness and throughput estimation.
- Important symbols: periodic worker `batadv_v_elp_periodic_work()`, throughput probe/update helpers, interface enable/disable/activate hooks, `batadv_v_elp_packet_recv()` RX path, and `struct batadv_v_metric_queue_entry` for deferred metric updates.
- Dependencies: uses cfg80211 station stats, ethtool link settings, RTNL, EWMA throughput state on hardif neighbors, and OGM-originator helpers from `bat_v_ogm.c`.
- Integration role: supplies per-link throughput estimates that BATMAN_V OGM routing consumes.
- Risks: mixed sleepable and RCU contexts force deferred work queues; throughput probing falls back to hardcoded defaults when drivers lack data; `rtnl_trylock()` failures intentionally skip updates, so metric freshness can vary.
- Study notes: key distinction from BATMAN_IV is metric source: active/passive throughput estimation instead of TQ windows. Wireless probing is explicit and tied to minstrel-like sampling assumptions.

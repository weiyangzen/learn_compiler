# Research: sources/bpf-next/drivers/net/ovpn/stats.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/stats.h`
**Purpose:** counter structures and inline increment helpers for peer VPN/link stats. **Important symbols/config:** `struct ovpn_peer_stat`, `struct ovpn_peer_stats`, `ovpn_peer_stats_increment*_rx/_tx()`. **Dependencies/integration:** consumed by datapath and netlink reporting. **Risks/study notes:** atomic64 counters avoid external locking but expose only monotonic totals; no reset helper besides reinit on peer creation.

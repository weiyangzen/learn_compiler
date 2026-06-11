# Research: sources/bpf-next/drivers/net/ovpn/stats.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/stats.c`
**Purpose:** zero-initializes per-peer RX/TX byte and packet counters. **Important symbols/config:** `ovpn_peer_stats_init()`. **Dependencies/integration:** used from peer allocation. **Risks/study notes:** minimal file; all increment/read behavior lives in the header and netlink dumping.

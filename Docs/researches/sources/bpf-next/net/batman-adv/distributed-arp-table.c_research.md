# Research: sources/bpf-next/net/batman-adv/distributed-arp-table.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/distributed-arp-table.c`
- Purpose: implements DAT as a local ARP/DHCP cache plus a DHT-style replication/lookup mechanism across candidate originators.
- Important symbols/config: local cache management (`batadv_dat_entry_hash_find/add`, purge worker), DHT routing (`batadv_dat_select_candidates`, `batadv_dat_forward_data`), ARP snooping helpers, DHCPACK parsers/snoopers, TVLV capability advertisement, and netlink dumping via `batadv_dat_cache_dump`.
- Dependencies/integration: depends on BLA claim ownership checks, TVLV registration, originator table traversal, send path helpers for `BATADV_P_DAT_DHT_GET/PUT/CACHE_REPLY`, and translation-table send functions; it is invoked from both local bridge-facing traffic and mesh-facing encapsulated traffic.
- Risks: VLAN awareness is hashed into DAT keys, but `batadv_compare_dat()` and `batadv_dat_entry_hash_find()` compare only IPv4 address, so hash-bucket collisions across VIDs would alias entries; candidate selection is an O(n) scan over originators per selection round; packet parsing assumes callers have set MAC/network headers correctly; DHCP option overload is explicitly unsupported.
- Study notes: the core fast paths are “snoop ARP request, answer locally if cached, else DHT_GET” and “snoop ARP/DHCP reply, populate cache, DHT_PUT”; the DHT is selection-based rather than a standalone storage protocol.

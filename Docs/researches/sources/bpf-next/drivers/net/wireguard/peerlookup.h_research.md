# Research: sources/bpf-next/drivers/net/wireguard/peerlookup.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/peerlookup.h`
Purpose: declarations and table/entry definitions for peer lookup structures. Important configuration: small fixed-size hash tables (`11` and `13` bits) with TODO comments to move to `rhashtable`.
Dependencies/integration: ABI-internal header used by device, peer, netlink, noise, and receive paths. Study notes: `index_hashtable_type` bitmask distinguishes handshake entries from keypair entries at shared indices.

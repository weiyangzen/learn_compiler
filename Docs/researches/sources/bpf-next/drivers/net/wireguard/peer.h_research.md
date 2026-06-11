# Research: sources/bpf-next/drivers/net/wireguard/peer.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/peer.h`
Purpose: peer and endpoint structure definitions plus lifecycle APIs. Important fields: endpoint/address-source tracking, tx/rx serial queues, staged packets, keypairs, handshake, timers, NAPI, byte counters, persistent keepalive.
Dependencies/integration: shared by nearly all runtime paths. Risks/study notes: `wg_peer_get()` blindly increments refcount while `wg_peer_get_maybe_zero()` is RCU-safe; endpoint union packs IPv4/IPv6 plus chosen source address state used by routing/socket code.

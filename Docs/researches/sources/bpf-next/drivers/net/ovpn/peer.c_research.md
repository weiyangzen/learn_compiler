# Research: sources/bpf-next/drivers/net/ovpn/peer.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/peer.c`
**Purpose:** peer object lifecycle, lookup, hashing, endpoint learning/floating, keepalive scheduling, and teardown. **Important symbols/config:** `ovpn_peer_new()/add()/del()/release()` manage refs and RCU teardown; `ovpn_peer_get_by_id/transp_addr/dst()` implement receive/transmit lookup; `ovpn_peer_endpoints_update()` learns local endpoint changes and floats transport addresses; `ovpn_peer_keepalive_work()` walks peers and either schedules keepalives or expires peers. **Dependencies/integration:** touches `bind`, `socket`, `crypto`, route lookup, netlink notifications, and per-device carrier state; relies on both `peer->lock` and `ovpn->lock`, plus RCU/nulls-hlist semantics. **Risks/study notes:** lock ordering and deferred release via `llist_head` are central; some paths intentionally notify userspace before final socket/ref cleanup; endpoint rehashing after float only happens in MP mode.

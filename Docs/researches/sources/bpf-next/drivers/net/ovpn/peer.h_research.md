# Research: sources/bpf-next/drivers/net/ovpn/peer.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/peer.h`
**Purpose:** full peer data model and exported peer-management API. **Important symbols/config:** `struct ovpn_peer` combines IDs, VPN addresses, transport bind/socket, TCP stream state, crypto state, `dst_cache`, keepalive timers, stats, delete reason, refcount/RCU state, and work items; inline `ovpn_peer_hold/put()` wrap `kref`. **Dependencies/integration:** shared across all OVPN datapath/control-path units. **Risks/study notes:** one struct carries both UDP and TCP transport state, so many fields are mode/protocol-specific; comments document ownership and locking boundaries and are worth treating as part of the contract.

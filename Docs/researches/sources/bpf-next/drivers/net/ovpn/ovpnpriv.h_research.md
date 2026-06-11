# Research: sources/bpf-next/drivers/net/ovpn/ovpnpriv.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/ovpnpriv.h`
**Purpose:** core per-device state definitions. **Important symbols/config:** `struct ovpn_peer_collection` maintains four lookup tables (`by_id`, `by_vpn_addr4`, `by_vpn_addr6`, `by_transp_addr`); `struct ovpn_priv` stores mode, lock, peer set or single `peer`, `gro_cells`, and shared keepalive work. **Dependencies/integration:** shared by peer/socket/netlink/I/O code; mode (`OVPN_MODE_P2P` vs `OVPN_MODE_MP`) drives most branching. **Risks/study notes:** MP tables mix regular hashtable and nulls-hlist patterns to support RCU-safe rehashing; `ovpn->lock` protects topology updates, not all peer internals.

# Research: sources/bpf-next/drivers/net/ovpn/netlink.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/netlink.c`
**Purpose:** generic-netlink control plane for the OpenVPN offload driver: interface lookup, peer CRUD, key CRUD, and async notifications. **Important symbols/config:** `ovpn_nl_pre_doit/post_doit` cache `struct ovpn_priv *` in `info->user_ptr`; `ovpn_nl_peer_precheck()` enforces attribute consistency across P2P/MP, IP families, keepalive pairs, TCP/UDP expectations; `ovpn_nl_send_peer()` and `ovpn_nl_send_key()` serialize state back to userspace; `ovpn_nl_*_notify()` multicast events on `OVPN_NLGRP_PEERS`. **Dependencies/integration:** drives `peer.c`, `socket.c`, `crypto.*`, bind handling, and generated family/policy definitions from `netlink-gen.h`; relies heavily on netdevice refs, RCU, extack messaging, and nested nla parsing. **Risks/study notes:** validation is largely open-coded beyond policy, so protocol drift is a maintenance risk; socket ownership rules are subtle (`TCP` must not carry remote IP attrs, `UDP` must); rehash-on-VPN-IP-change is signaled by `ovpn_nl_peer_modify()` returning `1`; notifications allocate with `GFP_ATOMIC`, so failure paths are intentionally lossy.

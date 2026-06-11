# Research: sources/bpf-next/drivers/net/ovpn/skb.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/skb.h`
**Purpose:** OVPN-specific skb control block and lightweight IP-version detection helper. **Important symbols/config:** `struct ovpn_cb` carries peer/key-slot/temp crypto buffer/payload offset/`MSG_NOSIGNAL` hint; `ovpn_skb_cb()` asserts it fits in `skb->cb`; `ovpn_ip_check_protocol()` safely inspects non-linear skb headers. **Dependencies/integration:** used by transport and crypto layers to stash per-packet context. **Risks/study notes:** `skb->cb` aliasing means every path must agree on ownership; `ovpn_ip_check_protocol()` only distinguishes IPv4/IPv6 and returns `0` otherwise.

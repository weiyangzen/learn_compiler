# Research: sources/bpf-next/drivers/net/ovpn/proto.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/proto.h`
**Purpose:** OpenVPN wire-format constants and inline helpers for opcode/key/peer ID extraction and composition. **Important symbols/config:** nonce sizing (`OVPN_NONCE_*`), header bit masks (`OVPN_OPCODE_*`), supported packet types (`OVPN_DATA_V1/V2`), and `ovpn_opcode_from_skb()`, `ovpn_peer_id_from_skb()`, `ovpn_key_id_from_skb()`, `ovpn_opcode_compose()`. **Dependencies/integration:** used by UDP/TCP ingress parsing and egress header creation. **Risks/study notes:** helpers assume caller already pulled enough skb headroom; V1 is recognized but not supported in the visible transport code.

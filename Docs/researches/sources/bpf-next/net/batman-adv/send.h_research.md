# Research: sources/bpf-next/net/batman-adv/send.h

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/send.h`
- Purpose: send/forwarding API surface and small inline wrappers for TT-based delivery.
- Important symbols: exported forward-packet lifecycle helpers, `batadv_send_skb_to_orig()`, raw broadcast/unicast send functions, broadcast queue/purge functions, and TT/gateway send helpers; inline `batadv_send_skb_via_tt()` and `_4addr()`.
- Dependencies/config: exposes packet subtype constants from `uapi/linux/batadv_packet.h`.
- Integration role: shared contract for routing, TP meter, TT TVLV, and upper mesh egress code.
- Risks/study notes: the API shape assumes ownership transfer of `skb` to send helpers; the header makes that contract important even though C types do not enforce it.

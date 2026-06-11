# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_h323.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_h323.h`
H.323 conntrack/NAT helper interface header for handling signaling, RTP expectations, and address rewriting.

- Important symbols: `RAS_PORT`, `Q931_PORT`, `H323_RTP_CHANNEL_MAX`, `struct nf_ct_h323_master`, `get_h225_addr()`, `struct nfct_h323_nat_hooks`, and RCU pointer `nfct_h323_nat_hook`.
- Dependencies: netfilter core, skb, types, H.323 ASN.1 types header, conntrack expectations, and tuple-common uapi.
- Integration role: master conntrack state stores original/NATed signaling and RTP ports; NAT helper methods cover rewriting multiple H.323 address forms and creating expectations for RTP/RTCP/T.120/H.245/Q.931 flows.
- Risks: H.323 is structurally complex and multi-channel. The wide NAT hook vtable suggests high coupling between parser state and packet rewriting logic; wrong offset/address handling can desynchronize signaling and media expectations.
- Study notes: pair this with the ASN.1/type headers first; the NAT hook signatures make more sense once the generated structures are familiar.

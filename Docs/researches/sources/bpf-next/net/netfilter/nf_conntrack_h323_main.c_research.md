# Research: sources/bpf-next/net/netfilter/nf_conntrack_h323_main.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_h323_main.c`
- Purpose: H.323 conntrack helper that parses H.245, Q.931, and RAS signaling, then creates related expectations for media/control flows and optional NAT rewrites.
- Important symbols/config: module params `default_rrq_ttl`, `gkrouted_only`, `callforward_filter`; exported RCU NAT hook `nfct_h323_nat_hook`; shared parser state `h323_buffer` and `nf_h323_lock`; helper entrypoints `h245_help`, `q931_help`, `ras_help`; helper registration objects `nf_conntrack_helper_h245`, `nf_conntrack_helper_q931[]`, `nf_conntrack_helper_ras[]`.
- Dependencies: conntrack core/expect/helper APIs, route lookups (`nf_ip_route`, `nf_ip6_route`) for call-forward filtering, H.323 decode routines (`DecodeMultimediaSystemControlMessage`, `DecodeQ931`, `DecodeRasMessage`), and ASN.1-derived H.225/H.245 types consumed via address extractors `get_h245_addr` and `get_h225_addr`.
- Integration role: turns control-plane payloads into conntrack expectations for RTP/RTCP, T.120, H.245, Q.931, and call-forwarded legs; updates timeouts from RRQ/RCF; delegates address rewriting to NAT hook callbacks when NAT is active.
- Risks: global buffer plus static decode objects are serialized by one spinlock, so all H.323 parsing is single-threaded and correctness depends on strict lock discipline; parsing intentionally accepts decode failures without dropping, which is resilient but can miss helper state; `nf_conntrack_helper_h245` is registered with `tuple.dst.protonum = IPPROTO_UDP` even though `h245_help()` parses TCP TPKT framing, which is a visible protocol-registration inconsistency worth checking.
- Study notes: follow the flow `get_tpkt_data` -> `process_q931`/`process_h245`/`process_ras` -> `expect_*`; fast-start handling is spread across setup/proceeding/connect/alerting/facility/progress and ultimately converges on `process_olc` and `process_h245_channel`.

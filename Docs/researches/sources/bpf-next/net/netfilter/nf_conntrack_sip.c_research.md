# Research: sources/bpf-next/net/netfilter/nf_conntrack_sip.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_sip.c`
- Purpose: large SIP/SDP conntrack helper that parses signalling, manages expectations for signalling and RTP/RTCP media, and optionally cooperates with NAT mangling hooks.
- Important symbols/config: module params `ports`, `sip_timeout`, `sip_direct_signalling`, `sip_direct_media`, `sip_external_media`; exported `nf_nat_sip_hooks`; parser/export helpers like `ct_sip_parse_request()`, `ct_sip_get_header()`, `ct_sip_parse_header_uri()`, `ct_sip_get_sdp_header()`. Runtime handlers include `process_*` request/response paths and `sip_help_udp()`/`sip_help_tcp()`.
- Dependencies/integration: depends heavily on conntrack expectations, helper private state `struct nf_ct_sip_master`, SDP parsing for media addresses/ports, route checks for external media, and NAT callbacks for address/port rewriting and TCP sequence adjustment.
- Risks/study notes: parser behavior is intentionally strict in many places and returns `NF_DROP` on several parse failures. TCP mode linearizes the skb and iterates SIP messages using `Content-Length`, then may call NAT seq-adjust hooks with the aggregate length delta. Media expectation policy is class-specific and influenced by the direct/external media module params.
